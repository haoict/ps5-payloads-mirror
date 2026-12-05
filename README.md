# PS5 Payloads Mirror

This repository contains an automated mirror of useful payloads for the PlayStation 5.

## Available Payloads

<!-- PAYLOADS_START -->
| Payload | Version | Description | Last Updated | Source | Download |
| --- | --- | --- | --- | --- | --- |
| **kstuff-ng** | `v1.04` | Next-generation kstuff with FPKG support (FW 1.00-13.60) | `2026-12-04` | [Source](https://github.com/EchoStretch/kstuff-ng/releases) | [Download](https://github.com/haoict/ps5-payloads-mirror/releases/download/payloads-mirror/kstuff-ng_v1.04.elf) |
| **kraken-mount** | `v0.4.4` | Mount pfkg games from SSD without installation | `2026-12-02` | [Source](https://github.com/quer3q/kraken-mount/releases) | [Download](https://github.com/haoict/ps5-payloads-mirror/releases/download/payloads-mirror/kraken-mount_v0.4.4.elf) |
<!-- PAYLOADS_END -->

## Support & Suggestions

If you have suggestions for a new payload to be added or if there's an important issue with some payload, please report them in the [Issues section](https://github.com/haoict/ps5-payloads-mirror/issues/new).

## Catalog schema & icons

`payloads.json` provides the legacy bare array format for compatibility with older tooling.
`payloads_v2.json` provides the newer catalog schema containing repository metadata (`name` and `icons_url: "icons.json"`).
Payloads reference an `icon_key`; `icons.json` maps those keys to base64 PNG,
JPEG or SVG data URIs under its `icons` object. Keys are content hashes, so
identical images share one entry. Images stay below 12,288 characters and remain
compatible with PS5 WebKit. `set_icon.py` and `add_payload.py` publish the image
data before saving the catalog reference. Updating payload releases preserves
these references. Payload Manager caches icon catalogs separately for seven days.
