# How to implement

A practical guide to a minimal Teltonika server with this library. The two complete programs at the end (TCP and UDP) compile and were run against the Teltonika wiki test vectors; the sections below explain them piece by piece.

## Install

```
go get github.com/layrz-software/teltonika-protocol
```

```go
import teltonika "github.com/layrz-software/teltonika-protocol"
```

The library only encodes and decodes. Listening, reading and writing on the network is your code.

## TCP server

### 1. Listen and handle each device in its own goroutine

```go
ln, err := net.Listen("tcp", ":20152")
for {
	conn, err := ln.Accept()
	go handle(conn) // one goroutine per device connection
}
```

### 2. Login handshake

A device opens the connection and sends its IMEI: a 2-byte length followed by the ASCII IMEI. `DecodeIMEI` checks the 15 digits. Answer `LoginAccept` (0x01) or `LoginReject` (0x00) before anything else.

```go
_ = conn.SetReadDeadline(time.Now().Add(loginTimeout))
imei, err := readIMEI(r) // reads the length, then calls teltonika.DecodeIMEI
if err != nil {
	_, _ = conn.Write([]byte{teltonika.LoginReject})
	return
}
_, err = conn.Write([]byte{teltonika.LoginAccept})
```

### 3. Read frames and decode them

TCP is a stream, so split it into whole frames with `Framer`, then call `Decode` on each one. `Decode` checks the preamble, the length and the CRC and returns an error wrapping `ErrBadData` for malformed data.

```go
sc := bufio.NewScanner(r)
sc.Buffer(make([]byte, 0, 4096), teltonika.DefaultMaxFrame)
sc.Split(teltonika.NewFramer(teltonika.DefaultMaxFrame).SplitFunc())
for sc.Scan() {
	p, err := teltonika.Decode(sc.Bytes(), teltonika.WithModel(model))
	...
}
```

### 4. AVL packets: records, IO elements and the ack

An `*AVLPacket` holds `Records`. Every IO element has its raw `Value` and, when the model table knows it, a `Param` and a converted `Reading`.

```go
for _, rec := range p.Records {
	fmt.Println(rec.Timestamp, rec.GPS.Latitude, rec.GPS.Longitude, rec.GPS.Speed)
	for _, io := range rec.IO {
		if io.Reading.Kind == teltonika.ReadingNumber {
			fmt.Printf("%s = %g %s\n", io.Param, io.Reading.Number, io.Reading.Unit)
		} else {
			fmt.Printf("io %d = %X\n", io.ID, io.Value)
		}
	}
}
```

Then acknowledge the number of records you accepted. The device resends the packet when the number does not match what it sent, so answer only once the records are safely stored.

```go
conn.Write(teltonika.EncodeAck(uint32(len(p.Records))))
```

### 5. GPRS packets (command responses)

A `*GPRSPacket` is the answer to a command. `ResponseText` returns its text; a Codec 14 device that refuses a command answers with a NAck, reported as `ErrCommandNAck`.

```go
text, err := teltonika.ResponseText(p)
if errors.Is(err, teltonika.ErrCommandNAck) {
	// the device refused the command
}
```

## Sending a command

Commands travel on the same open connection. Build the packet, call `Encode` and write the frame; the response arrives later on the same connection and is decoded like any other frame (step 5 above).

```go
// Any text, Codec 12.
p, err := teltonika.NewCommand("getinfo")

// A catalog command without arguments, checked against the model.
p, err = teltonika.BuildCommand(teltonika.ModelFMC640, teltonika.CmdGetStatus)

// A command with arguments, validated and with the syntax of the model.
text, err := teltonika.NewCommandBuilder(teltonika.ModelFMB920).GetParam(2004)
p, err = teltonika.NewCommand(text)

frame, err := p.Encode()
_, err = conn.Write(frame)
```

Commands are case-sensitive. A command sent while the device is in Deep Sleep is not received; in GPS Sleep and Online Deep Sleep it is. See [[Commands]] for the catalog and the commands each model supports.

## UDP server

`DecodeUDP` decodes a whole datagram (channel header, IMEI and AVL data). `EncodeUDPAck` builds the answer: the packet ID and AVL packet ID of the datagram you answer, and the number of records accepted.

```go
n, addr, err := pc.ReadFrom(buf)
p, err := teltonika.DecodeUDP(buf[:n], teltonika.WithModel(teltonika.ModelAuto))
ack := teltonika.EncodeUDPAck(p.PacketID, p.AVLPacketID, uint8(len(p.AVL.Records)))
_, err = pc.WriteTo(ack, addr)
```

In this library UDP only carries AVL data: there are no commands over UDP.

## Choosing the model

The model decides which table gives an IO element its meaning. You pass it with `WithModel`; the library never detects it by itself.

- **Known model:** `WithModel(teltonika.ModelFMC640)` uses that model's table first and the generic FMB table second.
- **Not known:** without an option, `ModelGeneric` uses the generic FMB table only. `ModelAuto` tries the truck family table first and the generic table second, so it resolves more elements on a device you know nothing about.
- **Detect it from the device:** send `NewGetVerCommand()`, parse the answer with `ParseGetVer` and call `DeviceInfo.Model()`. The TCP program below does this: it starts with `ModelAuto` and switches to the device's model when the `getver` answer arrives.

```go
info, err := teltonika.ParseGetVer([]byte(text))
if m, ok := info.Model(); ok {
	model = m
}
```

## Production notes

- Use one goroutine per connection, and set read deadlines (a login deadline, then an idle deadline) so dead connections do not pile up.
- Close the connection on any decode error: the stream cannot be resynchronized safely.
- Acknowledge only after the records are stored; the device keeps and resends what you did not acknowledge.
- Put a bounded queue or worker pool between the decoder and your storage so a slow database slows the reads instead of growing memory.
- Log the IMEI on every line.
- `Framer` and `Decode` validate the preamble, the length against `DefaultMaxFrame` and the CRC-16, and report malformed data as `ErrBadData`. Still, treat the content (coordinates, timestamps, IO values) as untrusted device data.

## Complete programs

### TCP

```go
// Command tcp is a minimal Teltonika TCP server: it accepts the IMEI login,
// decodes AVL data, acknowledges it and prints the answers to its commands.
package main

import (
	"bufio"
	"encoding/binary"
	"errors"
	"fmt"
	"io"
	"log"
	"net"
	"time"

	teltonika "github.com/layrz-software/teltonika-protocol"
)

const (
	loginTimeout = 10 * time.Second
	idleTimeout  = 5 * time.Minute
)

func main() {
	ln, err := net.Listen("tcp", ":20152")
	if err != nil {
		log.Fatal(err)
	}
	log.Printf("listening on %s", ln.Addr())
	for {
		conn, err := ln.Accept()
		if err != nil {
			log.Fatal(err)
		}
		go handle(conn) // one goroutine per device connection
	}
}

// readIMEI reads the login packet: a 2-byte length followed by the ASCII IMEI.
func readIMEI(r *bufio.Reader) (string, error) {
	head, err := r.Peek(2)
	if err != nil {
		return "", err
	}
	n := int(binary.BigEndian.Uint16(head))
	packet := make([]byte, 2+n)
	if _, err := io.ReadFull(r, packet); err != nil {
		return "", err
	}
	return teltonika.DecodeIMEI(packet) // checks the 15 digits
}

func handle(conn net.Conn) {
	defer conn.Close()
	r := bufio.NewReader(conn)

	// 1. Login: the device sends its IMEI, the server answers 0x01 or 0x00.
	_ = conn.SetReadDeadline(time.Now().Add(loginTimeout))
	imei, err := readIMEI(r)
	if err != nil {
		_, _ = conn.Write([]byte{teltonika.LoginReject})
		log.Printf("login rejected: %v", err)
		return
	}
	if _, err := conn.Write([]byte{teltonika.LoginAccept}); err != nil {
		return
	}
	log.Printf("imei %s connected", imei)

	// 2. Ask the device who it is. The answer arrives on this same connection.
	getver, _ := teltonika.NewGetVerCommand().Encode()
	if _, err := conn.Write(getver); err != nil {
		return
	}

	// 3. Read frames. The model is unknown until getver is answered.
	model := teltonika.ModelAuto
	sc := bufio.NewScanner(r)
	sc.Buffer(make([]byte, 0, 4096), teltonika.DefaultMaxFrame)
	sc.Split(teltonika.NewFramer(teltonika.DefaultMaxFrame).SplitFunc())
	for {
		_ = conn.SetReadDeadline(time.Now().Add(idleTimeout))
		if !sc.Scan() {
			break
		}
		p, err := teltonika.Decode(sc.Bytes(), teltonika.WithModel(model))
		if err != nil {
			log.Printf("imei %s: decode: %v", imei, err)
			return
		}
		switch p := p.(type) {
		case *teltonika.AVLPacket:
			printRecords(imei, p)
			// Ack only after the records are safely stored.
			if _, err := conn.Write(teltonika.EncodeAck(uint32(len(p.Records)))); err != nil { //nolint:gosec
				return
			}
		case *teltonika.GPRSPacket:
			text, err := teltonika.ResponseText(p)
			if errors.Is(err, teltonika.ErrCommandNAck) {
				log.Printf("imei %s: command refused", imei)
				continue
			}
			if err != nil {
				log.Printf("imei %s: %v", imei, err)
				continue
			}
			log.Printf("imei %s: response %q", imei, text)
			if info, err := teltonika.ParseGetVer([]byte(text)); err == nil {
				if m, ok := info.Model(); ok {
					model = m // decode the next frames with the device's own table
					log.Printf("imei %s: model %s, firmware %s", imei, m, info.Firmware)
				}
			}
		}
	}
	if err := sc.Err(); err != nil {
		log.Printf("imei %s: %v", imei, err)
	}
}

func printRecords(imei string, p *teltonika.AVLPacket) {
	log.Printf("imei %s: %s, %d records", imei, p.Codec(), len(p.Records))
	for _, rec := range p.Records {
		fmt.Printf("  %s lat=%.6f lon=%.6f speed=%d\n",
			rec.Timestamp.Format(time.RFC3339), rec.GPS.Latitude, rec.GPS.Longitude, rec.GPS.Speed)
		for _, io := range rec.IO {
			if io.Reading.Kind == teltonika.ReadingNumber {
				fmt.Printf("    %s = %g %s\n", io.Param, io.Reading.Number, io.Reading.Unit)
			} else {
				fmt.Printf("    io %d = %X\n", io.ID, io.Value) // raw value, always available
			}
		}
	}
}
```

### UDP

```go
// Command udp is a minimal Teltonika UDP server: it decodes the AVL data of
// every datagram and answers it.
package main

import (
	"log"
	"net"

	teltonika "github.com/layrz-software/teltonika-protocol"
)

func main() {
	pc, err := net.ListenPacket("udp", ":20152")
	if err != nil {
		log.Fatal(err)
	}
	defer pc.Close()
	log.Printf("listening on %s", pc.LocalAddr())

	buf := make([]byte, 2048)
	for {
		n, addr, err := pc.ReadFrom(buf)
		if err != nil {
			log.Fatal(err)
		}
		p, err := teltonika.DecodeUDP(buf[:n], teltonika.WithModel(teltonika.ModelAuto))
		if err != nil {
			log.Printf("%s: %v", addr, err)
			continue
		}
		if p.Type == teltonika.UDPAckPacket {
			continue // the device acknowledging something; nothing to do
		}
		log.Printf("imei %s: %d records", p.IMEI, len(p.AVL.Records))
		// Store the records first, then answer with the number accepted.
		ack := teltonika.EncodeUDPAck(p.PacketID, p.AVLPacketID, uint8(len(p.AVL.Records))) //nolint:gosec
		if _, err := pc.WriteTo(ack, addr); err != nil {
			log.Printf("%s: %v", addr, err)
		}
	}
}
```
