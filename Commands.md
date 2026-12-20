# Commands

The library builds the Teltonika SMS/GPRS commands a server sends to a device. Every command travels
in the same Codec 12 frame (a plain ASCII text payload, or Codec 14 addressed by
IMEI); what differs per model is which commands exist and the argument syntax.
This package builds the text, validates the arguments and frames it; the answer
of the device is returned as raw text, because the wiki documents no response
formats (the only parser is `ParseGetVer`).

## Sources

Read on 2026-12-20 from the Teltonika wiki. The FMB family set (69 commands) is
the same text on all eight FMB pages, filtered per command by the hardware list
of each command.

| Page | Revision |
|------|----------|
| <https://wiki.teltonika-gps.com/view/FMC640_SMS/GPRS_command_list> | oldid=50674 |
| <https://wiki.teltonika-gps.com/view/FMB_SMS/GPRS_Commands> | oldid=61793 |
| <https://wiki.teltonika-gps.com/view/FMB920_SMS/GPRS_Commands> | oldid=35385 |
| <https://wiki.teltonika-gps.com/view/FMC920_SMS/GPRS_Commands> | oldid=118561 |
| <https://wiki.teltonika-gps.com/view/FMC125_SMS/GPRS_Commands> | oldid=58579 |
| <https://wiki.teltonika-gps.com/view/FMC130_SMS/GPRS_Commands> | oldid=110137 |
| <https://wiki.teltonika-gps.com/view/FMB130_SMS/GPRS_Commands> | oldid=58565 |
| <https://wiki.teltonika-gps.com/view/FMC150_SMS/GPRS_Commands> | oldid=115855 |
| <https://wiki.teltonika-gps.com/view/FMM001_SMS/GPRS_Commands> | oldid=58583 |

## How commands are sent

A command is sent as a Codec 12 message (type `0x05`), or as a Codec 14 message addressed by the device IMEI. Use `NewCommand` for Codec 12 and `NewCommandIMEI` for Codec 14, then call `Encode` and write the frame to the device connection. See the [[Home]] page for the rest of the library.

## General rules

- Commands are case-sensitive and written in lower case.
- GPRS commands require Codec 12 (or Codec 14, addressed by IMEI).
- A GPRS command sent while the device is in Deep Sleep is not received. In GPS
  Sleep and Online Deep Sleep it is.
- The 160 character limit of `setparam` on the wiki is an SMS limit. It is not
  enforced for GPRS.

## The two command sets

- **FMB family set, 69 commands**: common (31), Bluetooth (5), features (7), OBD
  (8) and CAN adapter (18).
- **FMC640 set, 40 commands**: common (31), features (4) and LV-CAN200/ALL-CAN300
  (5).

24 commands are in both sets, 16 are FMC640-only (`getcfgtime`, `getnmeainfo`,
`can_info`, `tachocheck`, `tacho_connect`, `banlist`, `crashlog`,
`delete_all_sms`, `braminfo`, `getgnss`, `resetlimits`, `getlimits`, `scanfms`,
`scanevfms`, `klinecheck`, `odinfo`) and 45 are FMB-only. The union, the
catalog returned by `Catalog()`, has 85 commands.

Commands that need an OBD tracker or a Bluetooth OBD dongle: `obdinfo`,
`oemobdinfo`, `faultcodes`, `cleardtc`, `getvin`. The wiki also restricts
`go2sleep` to FMB965/FMB930, `oemreset` to FMB001, FMB003, FMC003, FMM003 and
FMM00A, and `lvcansetting`, `lvcanrefresh`, `lvcanreset`, `lvcancheck` to
FMB140. Those hardware limits are documentation only and are not enforced.

## Support per model

`Model.Supports(cmd)` and `Model.Commands()` apply these rules:

| Model | Commands | Rule |
|-------|----------|------|
| `ModelFMC640` | 40 | The FMC640 set |
| `ModelFMB130`, `ModelFMC125`, `ModelFMC130` | 63 | FMB family set minus `go2sleep`, `oemreset`, `lvcansetting`, `lvcanrefresh`, `lvcanreset`, `lvcancheck` |
| `ModelFMC150` | 45 | FMB family set minus `setdigout`, `cleardigoutprio`, `setigndigout`, `battery`, the 18 CAN adapter commands, `go2sleep` and `oemreset` |
| `ModelFMM001` | 46 | FMB family set minus `setdigout`, `cleardigoutprio`, `setigndigout`, the 18 CAN adapter commands, `go2sleep` and `oemreset` |
| `ModelFMB920`, `ModelFMC920` | 49 | FMB family set minus the 18 CAN adapter commands, `go2sleep` and `oemreset` |
| `ModelGeneric`, `ModelAuto`, any other model | 85 | Everything: the device is unknown. Where the syntax differs, the FMB family syntax is used |

Every command answers except `cpureset` and `getrecord` (both families) and
`lvcansimpletacho` on the FMC640 (`CommandInfo.HasResponse(model)`).

"x" means supported; "x (no response)" means supported but the device does not answer. The syntax shown is the FMB family form.

| Command | Section | FMC640 | FMC920 | FMB920 | FMC125 | FMC130 | FMB130 | FMC150 | FMM001 | Generic |
|---------|---------|--------|--------|--------|--------|--------|--------|--------|--------|--------|
| `getinfo` | common | x | x | x | x | x | x | x | x | x |
| `getver` | common | x | x | x | x | x | x | x | x | x |
| `getstatus` | common | x | x | x | x | x | x | x | x | x |
| `getgps` | common | x | x | x | x | x | x | x | x | x |
| `getio` | common | x | x | x | x | x | x | x | x | x |
| `ggps` | common |   | x | x | x | x | x | x | x | x |
| `readio #` | common | x | x | x | x | x | x | x | x | x |
| `cpureset` | common | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) |
| `fwstats` | common |   | x | x | x | x | x | x | x | x |
| `getrecord` | common | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) | x (no response) |
| `getimeiccid #` | common | x | x | x | x | x | x | x | x | x |
| `getimsi` | common |   | x | x | x | x | x | x | x | x |
| `getops` | common |   | x | x | x | x | x | x | x | x |
| `allver` | common |   | x | x | x | x | x | x | x | x |
| `getparam #[;#;#]` | common | x | x | x | x | x | x | x | x | x |
| `setparam #:#[;#:#...]` | common | x | x | x | x | x | x | x | x | x |
| `flush IMEI,APN,LOGIN,PASS,IP,PORT,MODE` | common | x | x | x | x | x | x | x | x | x |
| `countrecs` | common |   | x | x | x | x | x | x | x | x |
| `web_connect` | common | x | x | x | x | x | x | x | x | x |
| `deleterecords` | common | x | x | x | x | x | x | x | x | x |
| `setdigout ## Y1 Y2 Z1 Z2` | common | x | x | x | x | x | x |   |   | x |
| `cleardigoutprio ###` | common |   | x | x | x | x | x |   |   | x |
| `setigndigout ### Y1 Y2 Y3` | common |   | x | x | x | x | x |   |   | x |
| `battery` | common |   | x | x | x | x | x |   | x | x |
| `wdlog` | common |   | x | x | x | x | x | x | x | x |
| `defaultcfg` | common | x | x | x | x | x | x | x | x | x |
| `setkey <old> <new>` | common |   | x | x | x | x | x | x | x | x |
| `delkey <old>` | common |   | x | x | x | x | x | x | x | x |
| `bbread [#]` | common |   | x | x | x | x | x | x | x | x |
| `bbinfo [#]` | common |   | x | x | x | x | x | x | x | x |
| `sdformat` | common |   | x | x | x | x | x | x | x | x |
| `btgetlist #` | bluetooth |   | x | x | x | x | x | x | x | x |
| `btscan` | bluetooth |   | x | x | x | x | x | x | x | x |
| `btvisible #` | bluetooth |   | x | x | x | x | x | x | x | x |
| `btrelease [#]` | bluetooth |   | x | x | x | x | x | x | x | x |
| `btunpair all|<MAC>` | bluetooth |   | x | x | x | x | x | x | x | x |
| `fc_reset` | features |   | x | x | x | x | x | x | x | x |
| `towingreact` | features |   | x | x | x | x | x | x | x | x |
| `auto_calibrate:get` | features |   | x | x | x | x | x | x | x | x |
| `odoset:#` | features | x | x | x | x | x | x | x | x | x |
| `odoget` | features | x | x | x | x | x | x | x | x | x |
| `go2sleep` | features |   |   |   |   |   |   |   |   | x |
| `on_demand_trackingX` | features | x | x | x | x | x | x | x | x | x |
| `obdinfo` | obd |   | x | x | x | x | x | x | x | x |
| `oemobdinfo` | obd |   | x | x | x | x | x | x | x | x |
| `faultcodes` | obd |   | x | x | x | x | x | x | x | x |
| `cleardtc` | obd |   | x | x | x | x | x | x | x | x |
| `oemreset` | obd |   |   |   |   |   |   |   |   | x |
| `getvin` | obd |   | x | x | x | x | x | x | x | x |
| `obdoemdatasource:get:#` | obd |   | x | x | x | x | x | x | x | x |
| `obdoemdatasource:set:#:#` | obd |   | x | x | x | x | x | x | x | x |
| `lvcansetprog #` | can | x |   |   | x | x | x |   |   | x |
| `lvcangetprog` | can | x |   |   | x | x | x |   |   | x |
| `lvcangetinfo` | can | x |   |   | x | x | x |   |   | x |
| `lvcansimpletacho 0|1` | can | x (no response) |   |   | x | x | x |   |   | x |
| `lvcanclear 0|1|2` | can | x |   |   | x | x | x |   |   | x |
| `lvcanfaultcodes` | can |   |   |   | x | x | x |   |   | x |
| `lvcanopenalldoors` | can |   |   |   | x | x | x |   |   | x |
| `lvcanclosealldoors` | can |   |   |   | x | x | x |   |   | x |
| `lvcanopentrunk` | can |   |   |   | x | x | x |   |   | x |
| `lvcanblockengine` | can |   |   |   | x | x | x |   |   | x |
| `lvcanunblockengine` | can |   |   |   | x | x | x |   |   | x |
| `lvcanturninglights` | can |   |   |   | x | x | x |   |   | x |
| `lvcanhorn` | can |   |   |   | x | x | x |   |   | x |
| `lvcansetting:#,#` | can |   |   |   |   |   |   |   |   | x |
| `lvcanrefresh` | can |   |   |   |   |   |   |   |   | x |
| `lvcanreset` | can |   |   |   |   |   |   |   |   | x |
| `lvcancheck` | can |   |   |   |   |   |   |   |   | x |
| `lvcandtcclear` | can |   |   |   | x | x | x |   |   | x |
| `getcfgtime` | common | x |   |   |   |   |   |   |   | x |
| `getnmeainfo` | common | x |   |   |   |   |   |   |   | x |
| `can_info` | common | x |   |   |   |   |   |   |   | x |
| `tachocheck` | common | x |   |   |   |   |   |   |   | x |
| `tacho_connect` | common | x |   |   |   |   |   |   |   | x |
| `banlist` | common | x |   |   |   |   |   |   |   | x |
| `crashlog` | common | x |   |   |   |   |   |   |   | x |
| `delete_all_sms` | common | x |   |   |   |   |   |   |   | x |
| `braminfo` | common | x |   |   |   |   |   |   |   | x |
| `getgnss` | common | x |   |   |   |   |   |   |   | x |
| `resetlimits` | common | x |   |   |   |   |   |   |   | x |
| `getlimits` | common | x |   |   |   |   |   |   |   | x |
| `scanfms` | common | x |   |   |   |   |   |   |   | x |
| `scanevfms` | common | x |   |   |   |   |   |   |   | x |
| `klinecheck` | common | x |   |   |   |   |   |   |   | x |
| `odinfo` | features | x |   |   |   |   |   |   |   | x |

## Argument differences

| Command | FMB family (and generic) | FMC640 |
|---------|--------------------------|--------|
| `getparam` | 1 to 3 IDs joined with `;`: `getparam 2004;2005` | exactly 1 ID |
| `setparam` | `ID:value` pairs joined with `;`, no pair limit | up to 3 pairs |
| `setdigout` | `setdigout ## Y1 Y2 Z1 Z2`: 2 outputs (`0` off, `1` on, `?` ignore), optional timeouts Y1, Y2 in seconds, optional maximum speeds Z1, Z2 (the wiki does not state the unit) | `setdigout XXXX Y1 Y2 Y3 Y4`: 4 outputs, optional timeouts Y1 to Y4 in seconds, no speeds |
| `odoset` | kilometers | meters |
| `getimeiccid` | needs the GSM number in international format: `getimeiccid 37069012345` | no argument |
| `lvcansetprog` | 3 to 5 digits | 3 digits |

The builders take the odometer in meters always: `OdoSet(123000)` gives
`odoset:123` for an FMB family model and `odoset:123000` for the FMC640, and a
value that is not a multiple of 1000 is rejected for the FMB family.

### Optional trailing arguments

`setdigout` and `setigndigout` take positional optional values. Only the values
up to the last one provided are written, and a later one needs every earlier one:
timeouts may be fewer than the outputs (`setdigout 1? 5` sets only Y1), and
maximum speeds need the full list of timeouts first.

### `setparam` values

A value may not contain `;` or `:`, which delimit the pairs and the ID. Dots and
other punctuation, such as in an APN or an IP address, are fine. An empty value
is allowed.

## Firmware minimums

Documentation only, not enforced:

| Command | Firmware |
|---------|----------|
| `getimsi` | 03.10.02 |
| `on_demand_trackingX` | 03.25.06 |
| `go2sleep` | 03.27.10.Rev.482 |
| `lvcansetting` | 03.25.15.Rev.145 |
| `lvcanrefresh`, `lvcanreset`, `lvcancheck` | 03.25.16.Rev.281 |
| `lvcandtcclear` | 03.30.01.Rev.05 |

## Usage

```go
// Generic: any text, Codec 12 or Codec 14.
p, err := teltonika.NewCommand("getinfo")
p, err = teltonika.NewCommandIMEI("356307042441013", "getinfo")

// A catalog command without arguments, checked against the model.
p, err = teltonika.BuildCommand(teltonika.ModelFMC640, teltonika.CmdGetStatus)

// A command with arguments: the typed builder returns the text, and the same
// text goes into either codec.
b := teltonika.NewCommandBuilder(teltonika.ModelFMC640)
text, err := b.SetDigOut(teltonika.DigOutArgs{
	Outputs:  []teltonika.DigOutState{teltonika.DigOutOn, teltonika.DigOutOff, teltonika.DigOutIgnore, teltonika.DigOutIgnore},
	Timeouts: []uint32{30},
})
p, err = teltonika.NewCommand(text)

// The answer.
reply, err := teltonika.ResponseText(answer) // ErrCommandNAck for a Codec 14 NAck
```

A model that lacks a command gives `ErrUnsupportedCommand`; an invalid argument
gives an error wrapping `ErrBadValue`.
