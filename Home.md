# Phreakbyte — ChameleonUltra Wiki

**Phreakbyte edition** is an independent firmware and tooling distribution for
the ChameleonUltra hardware, maintained by [nieldk](https://github.com/nieldk)
at [sec1.dk](https://sec1.dk), built for fast, frictionless flashing and
iteration. It's a standalone project with its own roadmap, derived from
[RfidResearchGroup/ChameleonUltra](https://github.com/RfidResearchGroup/ChameleonUltra)
and licensed GPLv3.

- **Hardware:** ChameleonUltra / ChameleonLite (unmodified)
- **Repo:** [cylin577/ChameleonUltra](https://github.com/cylin577/ChameleonUltra) (this wiki's repo)
- **Upstream of this fork:** [nieldk/ChameleonUltra](https://github.com/nieldk/ChameleonUltra)
- **Live web console:** <https://chameleonultra.cylin577.fyi>

> **Legal / responsible use:** this firmware emulates and analyzes
> contactless card protocols for security research, interoperability
> testing and development. Only use it on cards and systems you own or are
> explicitly authorized to test. See
> [Legal / responsible use](https://github.com/cylin577/ChameleonUltra#legal--responsible-use)
> in the main README.

## Why Phreakbyte exists

Stock ChameleonUltra firmware ships a signed Nordic Secure DFU bootloader —
every update means `nrfutil`, signed packages, and driver handling. Phreakbyte
replaces that with a **UF2 drag-and-drop bootloader**: updating becomes "copy
a `.uf2` file onto a USB drive." Shorter build-flash-test loops are the whole
point.

The RFID/NFC feature set and client protocol are carried forward from
upstream, so existing tooling (e.g. ChameleonUltraGUI) keeps working.

## What's different from stock, at a glance

| | |
|---|---|
| **UF2 bootloader** | Flash by copying a `.uf2` onto the `CHAMELEON` mass-storage drive — no `nrfutil`, no signed packages, no driver install for routine updates. |
| **Stock-compatible** | The bootloader lives at the stock address and still speaks stock serial/BLE DFU as well as UF2 — stock firmware installs straight through it, no bootloader swap needed. |
| **Native cross-platform BLE** | The desktop CLI connects over BLE (Nordic UART) as well as USB, on every OS. |
| **Standalone modes** | Run captures and actions with no host attached — auth-trace, auto-clone, emulation sniffing, a BLE relay, a FIDO2/CTAP2 authenticator (`fido2`, Ultra only, since v2.15.0), an `hw gdb` memory/flash/breakpoint gateway, and more. See [Standalone Modes](Standalone-Modes). |
| **HF logic analyser** | `hw logic` — timestamped RC522 chip-select / field-LED edges plus an RC522 register log with values, plotted or exported as VCD. Ultra only. See [Logic Analyser](Logic-Analyser). |
| **Browser console** | A full device console that runs entirely in the browser over Web Bluetooth — no install. See [Web Console](Web-Console). |

Full feature map: [Differences from Upstream](Differences-from-Upstream).

## Quick start

1. **Install:** flash the prebuilt UF2, or build from source — see
   [Getting Started](Getting-Started).
2. **Connect:** desktop CLI (`software/script/chameleon_cli_main.py`, USB or
   BLE) or the [web console](https://sec1.dk/phreakbyte.html) (BLE only, no
   install).
3. **Explore:** `hw version` to confirm you're on Phreakbyte firmware,
   `standalone ls` for the standalone-mode menu, `help` for the full command
   tree.

## Where things live

- **Firmware & client source:** this repo, `firmware/` and `software/script/`.
- **In-repo docs** (kept in sync with the code, linked from the pages here):
  [docs/README.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/README.md).
- **Upstream general usage** (protocol coverage, card types, base CLI):
  mirrored locally below — see [The stock ChameleonUltra guide](#the-stock-chameleonultra-guide-mirrored).
  Upstream source: [RfidResearchGroup/ChameleonUltra wiki](https://github.com/RfidResearchGroup/ChameleonUltra/wiki).

## Pages in this wiki

- [Getting Started](Getting-Started) — install, build, connect, first commands.
- [Standalone Modes](Standalone-Modes) — what runs with no host attached, and how to arm it.
- [Logic Analyser](Logic-Analyser) — `hw logic`: RC522/field-LED trace, plots and VCD export. Ultra only.
- [LED States](LED-States) — every LED combination: colours, animations, DFU blink, standalone feedback.
- [GDB Gateway](GDB-Gateway) — memory/flash access and real hardware breakpoints over GDB's remote protocol, from USB, BLE, or a browser.
- [Web Console](Web-Console) — the browser-based device console at sec1.dk/phreakbyte.html.
- [Building & Flashing](Building-and-Flashing) — build from source, the UF2/DFU flash paths, reverting to stock.
- [Differences from Upstream](Differences-from-Upstream) — the full feature map vs. RRG upstream, and vs. Proxmark3.
- [Command Reference](https://github.com/cylin577/ChameleonUltra/blob/main/docs/command.md) — every CLI command, auto-generated from the parser.
- [FAQ / Troubleshooting](FAQ-and-Troubleshooting).

## The stock ChameleonUltra guide (mirrored)

The pages below are a snapshot of the upstream
[RfidResearchGroup wiki](https://github.com/RfidResearchGroup/ChameleonUltra/wiki)
(itself auto-generated from
[ChameleonUltraDocs](https://github.com/RfidResearchGroup/ChameleonUltraDocs)),
vendored here so this wiki is self-contained. They document **stock**
ChameleonUltra behaviour; where Phreakbyte differs, the pages above win.
Upstream may have moved ahead — check the RRG wiki if something here looks
stale. The fork-annotated [whitepaper](technical_whitepaper) is the one
mirrored page that has been edited for this fork.

- [Quickstart](quickstart) · [CLI](cli) · [GUIs](gui) ·
  [ChameleonUltraGUI](chameleonultragui) · [MTools BLE](mtoolsble)
- [Firmware](firmware) · [Hardware](hardware) ·
  [Troubleshooting](troubleshooting)
- [Development](development) · [SDKs](sdk) · [Protocol](protocol)
- [FAQ (upstream)](faq) · [Modding](modding)
