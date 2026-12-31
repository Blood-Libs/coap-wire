# Changelog

All notable changes to `coap_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Zero-allocation error taxonomy (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `CoapError` covering UDP headers, token lengths, reserved option
    nibbles, delta/number overflows, empty `0xFF` payload markers, Block-Wise/Observe bounds,
    RFC 8323 TCP/WS framing, and RFC 6690 Link-Format syntax errors.
- **CoAP UDP Header & Message Codes (`header.blood`):**
  - `MessageType` (`Confirmable`, `NonConfirmable`, `Acknowledgement`, `Reset`), `RequestMethod`
    (`GET`..`iPATCH`), `ResponseCode` (`2.01`..`5.08`), `SignalingCode` (`7.01`..`7.05`),
    `MessageClass`, `MessageCode` (`class`/`detail`, `"c.dd"` format & parse), inline 8-byte `Token`,
    and strict RFC 7252 `Header` codec (`version == 1`, `tkl 0..=8`).
- **Delta-Encoded Options & Typed Option Codecs (`options.blood`):**
  - 24 official `CoapOption` variants (`IfMatch`..`RequestTag`) + `Unknown(u16)` and RFC 7252
    Section 5.4.6 option property helpers (`is_critical`, `is_unsafe_to_forward`, `is_no_cache_key`,
    `is_repeatable`).
  - Minimal big-endian `uint` codecs (`0..=4` and `0..=8` bytes, never emitting leading zeros).
  - `BlockValue` (RFC 7959 `Block1`/`Block2`, 20-bit `num`, `more`, `szx 0..=6` -> `16..=1024` B).
  - `ObserveAction`, 24-bit `decode_observe`/`encode_observe`, and RFC 7641 Section 3.4
    `observe_is_newer` wrap-around comparison.
  - 47-entry IANA `ContentFormat` registry + `Unknown(u16)`.
  - Zero-alloc `@derive(Copy)` `OptionView`, `OptionIter`, `scan_options_and_payload`, and
    canonical delta/length header encoders.
- **Zero-Alloc Packet View & Canonical Encoder (`packet.blood`):**
  - Compact 48-byte `@derive(Copy)` `PacketView` with strict RFC 7252 validation and typed option
    getters.
  - Zero-alloc streaming `SliceWriter` and `reencode_view_into_slice`.
  - Owned `Packet` with stable ascending option-number sort on `encode_packet` /
    `encode_packet_into` / `encode_packet_with_limit`.
- **CoAP over TCP, TLS & WebSockets (`tcp.blood`):**
  - RFC 8323 `TcpPacketView` (`@derive(Copy)`), `TcpStreamIter`, `parse_ws`, `encode_tcp_packet`,
    `encode_ws_packet`, supporting all length nibbles (`0..=12`, `13` `+1B`, `14` `+2B`, `15` `+4B`)
    and signaling option constants.
- **CoRE Link Format (`link_format.blood`):**
  - RFC 6690 zero-alloc `LinkFormatIter` and `LinkAttrIter`, `unquote_link_value`, owned
    `parse_link_format`, and `format_link_entries`.
- **Verification suite:**
  - 30 tests across `header_tests.blood`, `options_tests.blood`, `packet_tcp_link_tests.blood`, and
    `property_tests.blood`, including three `@budget(max_heap_allocs: 0)` proofs, `std.Tape`
    round-trip property tests, and zero-trap fuzzing.
