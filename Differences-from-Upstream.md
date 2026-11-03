# Differences from Upstream

Phreakbyte is derived from
[RfidResearchGroup/ChameleonUltra](https://github.com/RfidResearchGroup/ChameleonUltra)
(~300 commits ahead, roughly 15,000 added lines across 85 files at time of
writing) and remains GPLv3. For general device usage, protocol coverage, and
the base CLI, see the
[upstream wiki](https://github.com/RfidResearchGroup/ChameleonUltra/wiki) —
this page and wiki only cover what's **specific to Phreakbyte**.

## Headline differences

| | |
|---|---|
| **UF2 bootloader** | Composite UF2 (MSC) + CDC serial DFU bootloader — drag-and-drop updates over a virtual mass-storage drive, no external flasher. |
| **Stock-compatible** | Lives at the stock bootloader address and still speaks stock serial/BLE DFU — stock firmware installs straight through it, no bootloader swap. |
| **Native cross-platform BLE client** | `chameleon_ble.py` — the desktop CLI connects over BLE (Nordic UART) natively on every OS, not just USB-CDC. |
| **Standalone-mode framework** | Host-less captures/actions, results pulled later. See [Standalone Modes](Standalone-Modes). |
| **GDB gateway** | Memory/flash access and real hardware breakpoints over GDB's remote protocol, no SWD. See [GDB Gateway](GDB-Gateway). |
| **Browser console** | A full device console running entirely in the browser over Web Bluetooth. See [Web Console](Web-Console). |
| **HF-14A sniffing + relay** | Passive tap sniff, active sniff with Proxmark3 `.trace` export/import, and a two-device BLE relay standalone mode. |
| **LF FDX-B (134.2 kHz)** | Animal-tag read/write, FDX-B as an emulation slot type (`lf fdxb econfig`), plus a broader T55xx toolset (detect/read/write/wipe/dump/restore/chk/bruteforce/config/protect/recoverpw). |
| **DESFire EV3 slots** | `TAG_TYPE_DESFIRE_EV3_2K/4K/8K` emulation slot types alongside EV1/EV2; `hf des eload` labels the slot from the credential generation. |
| **HF logic analyser** | `hw logic` — timestamped RC522 chip-select / field-LED edges plus an RC522 register log with values, plotted or exported as VCD. Ultra only. See [Logic Analyser](Logic-Analyser). |
| **Multi-tap button actions** | A button's short-press function fires only after N taps (1–5 per button) with an adjustable inter-tap threshold (default 250 ms, 50–1000 ms) — `hw settings multitap`, also in the web console's Device tab. |
| **DFU behaviour & versioning** | Firmware downgrade prevention removed; version string from `git describe` against `v*.*` tags. See [versioning.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/versioning.md). |

Full component-by-component breakdown (files touched, what lives where):
[fork-overview.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/fork-overview.md).

## vs. Proxmark3

A detailed, per-feature parity comparison against Proxmark3 (Iceman) —
MIFARE Classic/Plus/DESFire, Ultralight/NTAG, LF, sniffing/relaying, and
where the RF front-end fundamentally differs (CU has no FPGA/ADC for raw
sample-level capture) — lives at
[phreakbyte-vs-pm3.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/phreakbyte-vs-pm3.md).

Bottom line from that doc: for everyday RFID auditing — cracking/cloning
MIFARE Classic, emulating and key-handling DESFire/MIFARE Plus, common LF
tags, protocol-level sniffing/relaying, and moving dumps/traces to and from a
Proxmark3 — Phreakbyte gives you command, workflow, and file-format parity in
a battery-powered, multi-slot, standalone pocket device. The real difference
is the RF front end: PM3's FPGA+ADC does raw sample-level capture and
arbitrary waveform synthesis that the Ultra's MFRC522 + nRF52840 NFC
peripheral architecture can't.

## HF-14A sniff → Proxmark3 trace export

Live and standalone HF14A sniffing can export to Proxmark3's `.trace` format
for cross-tool analysis. Details:
[hf14a-sniff-pm3-trace.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/hf14a-sniff-pm3-trace.md).
