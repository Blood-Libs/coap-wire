# NOTICE

`coap_wire` (`Blood-Libs/coap-wire`) is an independent, clean-room pure Blood
implementation of the Constrained Application Protocol (CoAP) binary wire codec,
zero-allocation packet views, delta-encoded option codecs, Block-Wise options,
Observe helpers, CoAP-over-TCP/WebSockets framing, and CoRE Link Format parser.

## Upstream Reference Studied

- **Project:** `coap-lite` (`martindisch/coap-lite`)
- **Repository:** <https://github.com/martindisch/coap-lite>
- **Commit SHA studied:** `5c29d9fb5376b4f2833a7bcf52f116bac8e0fb36` (2026-12-31)
- **Rust crate reference:** `coap-lite` `0.13.3` (crates.io)
- **Original Copyright:** Copyright (c) 2019 Martin Disch (with `link_format.rs`
  contributions originally Copyright 2019 Google LLC, modifications Copyright (c) 2021
  Jiayi Hu, Martin Disch)
- **Original License:** Dual-licensed under `MIT OR Apache-2.0`

## IETF Specifications Implemented

- **RFC 7252:** The Constrained Application Protocol (CoAP)
- **RFC 7641:** Observing Resources in the Constrained Application Protocol (CoAP)
- **RFC 7959:** Block-Wise Transfers in the Constrained Application Protocol (CoAP)
- **RFC 8323:** CoAP (Constrained Application Protocol) over TCP, TLS, and WebSockets
- **RFC 6690:** Constrained RESTful Environments (CoRE) Link Format
- **RFC 7967 / RFC 8132 / RFC 8516 / RFC 8613 / RFC 8768 / RFC 9175:** Extended CoAP
  methods, response codes, and option numbers (No-Response, FETCH/PATCH/iPATCH,
  Too Many Requests, OSCORE, Hop-Limit, Echo, Request-Tag)

This repository contains no code copied verbatim from `coap-lite`; all Blood source
files are original implementations written to conform byte-for-byte with the IETF CoAP
wire specifications and are licensed under the MIT License (see `LICENSE`).
