# Teltonika Protocol

A stdlib-only Go encoder, decoder and TCP stream framer for the Teltonika data sending protocols. It covers every codec described in the [Teltonika wiki](https://wiki.teltonika-gps.com/view/Teltonika_Data_Sending_Protocols): Codec 8, Codec 8 Extended and Codec 16 (AVL data) and Codec 12, 13, 14, 15 and 17 (GPRS messages).

The library only encodes and decodes. It has no TCP or UDP server, and its structures are its own: converting them into another format is up to the caller.

## Pages

- [[Commands]]: the catalog of GPRS commands, which models support them and how to build them.
- [[Compatibility list|Compatibility-list]]: the models tested on real devices.
- [[How to implement|How-to-implement]]: a minimal TCP and UDP server, step by step.

Source code and API reference: <https://github.com/layrz-software/teltonika-protocol> and <https://pkg.go.dev/github.com/layrz-software/teltonika-protocol>.
