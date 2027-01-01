# `coap_wire` — Pure Blood Zero-Alloc CoAP Wire Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/coap-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/coap-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/coap-wire@v0.1.0 --name coap_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/coap-wire/](https://blood-libs.github.io/coap-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.209 ms | 0.458 ms | **Blood 2.20× faster** |
| WASM32 `Oz` gz | 3.2 KiB | 11.9 KiB | -73% |
| Native ELF / RSS | 148.0 KiB / 1908 KiB | 309.6 KiB / 2236 KiB | -52% ELF |
| LLVM Tests | 30/30 passed (1.13s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Compact, clean-room, zero-allocation binary codec for **CoAP (Constrained Application Protocol)**
in pure **Blood `v0.0.26`**, implementing:

- **RFC 7252** — CoAP over UDP (4-byte header, inline `0..=8`-byte token, canonical delta-encoded options, `0xFF` payload marker)
- **RFC 7641** — Observe option (`0..=3`-byte 24-bit sequence numbers, Register/Deregister, serial-number wrap-around freshness)
- **RFC 7959** — Block-Wise Transfers (`Block1` / `Block2` `BlockValue` with `num`, `more`, `szx` `0..=6` -> `16..=1024` bytes, `Size1` / `Size2`)
- **RFC 8323** — CoAP over TCP, TLS, and WebSockets (variable length nibbles `0..=12`, `13` `+1B`, `14` `+2B`, `15` `+4B`, signaling codes `7.01..7.05`, multi-frame stream iterator)
- **RFC 6690** — CoRE Link Format (`/.well-known/core`) zero-allocation parser and formatter

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero disk/network I/O — runs identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Zero-allocation views:** `PacketView` (48 B `@derive(Copy)`), `OptionIter` (`@derive(Copy)`),
  `TcpPacketView` (`@derive(Copy)`), `TcpStreamIter`, `LinkFormatIter`, and `SliceWriter` parse,
  iterate, and re-encode CoAP packets with **0 heap allocations** (proved by `@budget(max_heap_allocs: 0)` tests).
- **Strict RFC compliance:** Rejects UDP `version != 1`, token lengths `9..=15`, reserved option
  delta/length nibbles `15`, option number overflow past `65535`, `0xFF` payload markers with empty
  payloads, reserved `BlockValue` `szx == 7`, and oversized compact `uint` fields.
- **Canonical owned encoder:** `Packet` accepts options in any order and stably sorts them by option
  number on `encode_packet` / `encode_packet_into`, preserving relative order of repeatable options
  (`Uri-Path`, `Uri-Query`, `ETag`, `If-Match`, etc.).

## Installation

Add `coap_wire` to your `package.blood`:

```blood
Package {
    name: "my_iot_app"
    src: "."
    deps: [
        Dep { name: "coap_wire", git: "https://github.com/Blood-Libs/coap-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Decode & Option Iteration (RFC 7252)

```blood
let view: coap_wire.PacketView = coap_wire.PacketView.parse(datagram)?
let mid: u16 = view.header.message_id
let code: coap_wire.MessageCode = view.header.code
let tok: [u8] = view.token()

let it: coap_wire.OptionIter = view.options()
loop {
    match it.next()? {
        .Some(ov) => {
            if ov.option() == .Block2 {
                let blk: coap_wire.BlockValue = coap_wire.BlockValue.decode(ov.value)?
                let _ = blk.byte_offset()
            }
        },
        .None => break,
    }
}
let body: [u8] = view.payload()
```

### Build & Encode a Canonical CoAP Packet

```blood
let p: coap_wire.Packet = coap_wire.Packet.new(.Confirmable, coap_wire.MessageCode.post(), 0x1234u16)
p.set_token([0xA1u8, 0xB2u8, 0xC3u8, 0xD4u8])?
p.set_uri_path("/sensors/temp")
p.set_content_format(.ApplicationSenmlCbor)
p.set_observe(42u32)?
p.set_block2(coap_wire.BlockValue.from_size(0u32, true, 64u32)?)
p.set_payload_bytes([0xA1u8, 0x61u8, 0x76u8, 0x18u8, 0x19u8])

let wire: Vec<u8> = coap_wire.encode_packet(p)?
```

### CoAP over TCP / WebSockets (RFC 8323)

```blood
let frame: Vec<u8> = coap_wire.encode_tcp_packet(p)?
let it: coap_wire.TcpStreamIter = coap_wire.TcpStreamIter.new(frame.view_of())
let .Some(view) = it.next()? else { return }
```

### CoRE Link Format (RFC 6690 `/.well-known/core`)

```blood
let entries: Vec<coap_wire.LinkEntry> = coap_wire.parse_link_format(
    "</sensors/temp>;rt=\"temperature-c\";if=\"sensor\";obs"
)?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-allocation `@derive(Copy, Eq, Show)` `CoapError` taxonomy |
| `header.blood` | `MessageType`, `RequestMethod`, `ResponseCode`, `SignalingCode`, `MessageClass`, `MessageCode`, inline `Token` (`[u8; 8]`), `Header` |
| `options.blood` | 24+ `CoapOption`s + RFC 7252 flags, compact BE `uint` codecs, `BlockValue` (RFC 7959), `Observe` (RFC 7641), `ContentFormat` IANA registry, `OptionView`, `OptionIter` |
| `packet.blood` | Zero-alloc `PacketView` (`@derive(Copy)`), streaming `SliceWriter`, `reencode_view_into_slice`, owned `Packet` with stable canonical option-sorted encoding |
| `tcp.blood` | RFC 8323 CoAP-over-TCP/TLS/WebSockets `TcpPacketView`, `TcpStreamIter`, encoders, and signaling option constants |
| `link_format.blood` | RFC 6690 CoRE Link Format zero-alloc `LinkFormatIter` / `LinkAttrIter`, `unquote_link_value`, `parse_link_format`, `format_link_entries` |

## Feature Parity vs Upstream (`martindisch/coap-lite` `0.13.3`)

| Feature | Status | Notes |
|---|---|---|
| UDP 4-byte Header (`version == 1`, `MessageType`, `tkl 0..=8`, `MessageCode`, `message_id`) | Full | Strictly rejects `version != 1` and `tkl 9..=15` |
| All RFC 7252 / 7959 / 8132 / 8516 / 8768 request & response codes + `c.dd` format/parse | Full | Plus RFC 8323 class-7 signaling codes (`7.01..7.05`) |
| Delta-encoded options (`0..=12`, `13` `+1B`, `14` `+2B`, rejecting `15` & `> 65535`) | Full | Includes `coap-lite` 0.13.1 delta-257 and overflow regressions |
| `0xFF` payload marker with strict non-empty payload check | Full | Rejects `0xFF` followed by 0 bytes (RFC 7252 Section 3) |
| 24+ official `CoapOption`s + `Unknown(u16)` + critical/elective/unsafe/no-cache-key flags | Full | Covers all 21 `coap-lite` options plus `HopLimit`, `Echo`, `RequestTag` |
| Compact BE `uint` option value codecs (0–4B / 0–8B, no leading zeros) | Full | Zero-alloc stack buffer + `Vec<u8>` helpers |
| `BlockValue` (RFC 7959 `Block1` / `Block2`: 20-bit `num`, `more`, `szx 0..=6`) | Full | Supports full 20-bit `num` (3-byte option) and rejects reserved `szx == 7` |
| `Observe` helpers (RFC 7641: `Register`/`Deregister`, 24-bit seq, wrap-around freshness) | Full | Pure codec helpers (`Subject` stateful registry out of scope for wire core) |
| `ContentFormat` IANA registry | Full | 47 IANA entries + `Unknown(u16)` |
| Zero-alloc `PacketView`, `OptionIter`, `SliceWriter` (`@budget(max_heap_allocs: 0)`) | Beyond upstream | `coap-lite` allocates `BTreeMap` + `LinkedList` + `Vec` per option |
| Owned `Packet` with stable option-number sorting on encode | Full | Preserves order of repeatable options |
| CoAP-over-TCP/TLS/WebSockets framing (RFC 8323, len nibbles `0..=15`) | Beyond upstream | Full 0/1/2/4-byte extended length + multi-frame `TcpStreamIter` + WS mode |
| CoRE Link Format (`/.well-known/core`, RFC 6690) | Full | Zero-alloc `LinkFormatIter` / `LinkAttrIter` + owned parser & formatter |
| Stateful `BlockHandler` cache / UDP socket server / `coap-message` Rust trait bridges | Out of scope | Pure `caps: []` wire library by design; transport/cache belongs in host layer |

## Known Limitations

- `PacketView` uses `u32` internal byte offsets (supporting datagrams up to 4 GiB while keeping
  `@derive(Copy)` at 48 bytes).
- Stateful network/session helpers (`Subject` observer tables, LRU `BlockHandler` reassembly caches,
  UDP/TCP sockets, DTLS/TLS) are intentionally excluded so the crate remains `caps: []` and
  freestanding `wasm32-unknown-unknown` compatible.
- `ContentFormat` covers the core IANA CoAP Content-Formats registry; any newly assigned or private
  format ID is preserved losslessly via `ContentFormat.Unknown(u16)`.

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

All 30 tests pass with `0` failures, `0` refusals, and `0` lint findings, including three
`@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip property tests, and zero-trap fuzzing.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `coap-lite` 0.13.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`8093346933493974439`), ABBA interleaving, and `5×` liveness gates. Full harness and all 140 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 137-coap-wire Benchmark Workload (CoAP RFC 7252 UDP Decode + Option Iteration + Selective Re-encode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.209 ms/call | 0.458 ms/call | **Blood 2.20× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1908 KiB | 2236 KiB | -15% |
| **Native ELF binary** (stripped release) | 148.0 KiB | 309.6 KiB | -52% |
| **Release build time** (cold) | 1.6s | 5.0s | 3.1× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.246 ms/call | 0.804 ms/call | **Blood 3.27× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 8.0 KiB / **3.8 KiB** | 29.3 KiB / 12.0 KiB | -69% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 5.9 KiB / **3.2 KiB** | 25.7 KiB / 11.9 KiB | -73% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (1.13s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.20× faster natively** (`0.209 ms` vs `0.458 ms`) and **Blood is 3.27× faster in WASM32** (-73% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -15% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE)). Independent clean-room Blood
implementation referencing IETF RFCs 6690, 7252, 7641, 7959, and 8323, and `martindisch/coap-lite`
(see [NOTICE.md](NOTICE.md)).
