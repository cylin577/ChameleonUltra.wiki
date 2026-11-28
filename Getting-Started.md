# Getting Started

## 1. Install the firmware

**Prebuilt UF2 (recommended):** follow
[UF2_INSTALL.md](https://github.com/cylin577/ChameleonUltra/blob/main/firmware/tools/UF2_INSTALL.md).
Short version: put the device into the bootloader, then drag the `.uf2` file
onto the `CHAMELEON` mass-storage drive that appears. [Releases](https://github.com/cylin577/ChameleonUltra/releases)
ship both the regular images and `ultra-/lite-standalone-*` variants (a RAM-fitted
subset of standalone modes prebuilt), plus `dfu-bl`/`dfu-full` first-install
and `fullimage` SWD images — see
[Building & Flashing § Prebuilt releases](Building-and-Flashing#prebuilt-releases).

**Build from source:**

```sh
cd firmware
./build.sh
./flash-uf2-app.sh
```

Other flash paths (`flash-dfu-app.sh`, `flash-dfu-full.sh`) remain available
for SWD and signed-DFU workflows — see
[Building & Flashing](Building-and-Flashing).

Standalone modes (auto-clone, the GDB gateway, the FIDO2 authenticator, etc.)
are **excluded by default** to keep the image small — opt in to the ones you
want before building. FIDO2 is Ultra-only (`STANDALONE_FIDO2=1`) and also ships
in its own `ultra-fido2-*` release image. See
[Standalone Modes](Standalone-Modes#enabling-modes-at-build-time) and
[FIDO2 / CTAP2 Authenticator](FIDO2-CTAP2-Authenticator).

## 2. Connect

### Desktop CLI

```sh
cd software/script
python3 -m pip install -r requirements.txt
python3 chameleon_cli_main.py
```

Then, inside the CLI:

```
hw connect
hw version
```

`hw connect` works over USB or BLE (Nordic UART) — native on every desktop
OS, not just the platforms that have USB CDC drivers. `hw version` confirms
you're actually talking to Phreakbyte firmware and reports the firmware
build.

### Browser console (no install)

Open <https://sec1.dk/phreakbyte.html> in a Web-Bluetooth-capable browser
(Chrome/Edge, desktop or Android — not Safari/Firefox), click **Connect**,
and pick your device. See [Web Console](Web-Console) for a full tour.

## 3. First things to try

- `help` — full live command tree.
- `standalone ls` — list standalone modes built into your firmware, and
  their status.
- `slot list` — the 8 HF + 8 LF emulation slots.
- `hf 14a scan` — read whatever card is on the antenna.
- `hw logic capture field_led --ms 500 --plot` — see the field LED (and
  RC522 traffic) over time, Ultra only. See [Logic Analyser](Logic-Analyser).

## 4. Where to go next

- Running something with no host attached → [Standalone Modes](Standalone-Modes).
- Debugging the firmware itself (memory/flash access, hardware breakpoints,
  disassembly) → [GDB Gateway](GDB-Gateway).
- Full command list → [docs/command.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/command.md).
- Something not matching this page → [FAQ / Troubleshooting](FAQ-and-Troubleshooting).
