# FAQ / Troubleshooting

## Is this the same as RfidResearchGroup/ChameleonUltra?

No — Phreakbyte is a standalone, independently maintained fork (with RRG's
knowledge of the detachment), not a branch that gets regularly re-merged. It
carries forward the RFID/NFC feature set and client protocol, so existing
tooling (e.g. ChameleonUltraGUI) keeps working, but has its own roadmap. See
[Differences from Upstream](Differences-from-Upstream).

## A standalone mode isn't showing up in `standalone ls`

Every mode is excluded at build time by default. If `standalone set-mode
<name>` can't find it, it most likely wasn't built in — check
`firmware/standalone_modes.mk` (or whoever built your firmware's choices),
or rebuild with that mode's flag set. See
[Standalone Modes § Enabling modes at build time](Standalone-Modes#enabling-modes-at-build-time).

## The prebuilt standalone image is missing a mode

Release images ship only a RAM-fitted subset — Ultra: `authtrace`, `emultrace`,
`slot-cycle`, `nfc-canary`, `hf14a-tap-sniff`, `read_replay`; Lite:
`emultrace`, `slot-cycle`, `nfc-canary`, `gdb_gateway`. FIDO2 ships separately
as the Ultra-only `ultra-fido2-*` image since v2.15.0 — see
[FIDO2 / CTAP2 Authenticator](FIDO2-CTAP2-Authenticator). Anything else needs
your own build — see
[Standalone Modes § Prebuilt standalone images](Standalone-Modes#prebuilt-standalone-images).

## My button's short-press function doesn't fire on one press

Multi-tap may be configured: a short-press function runs only after the
configured number of taps (1–5, default 1) with up to `threshold_ms` between
taps. Check `hw settings multitap` (or the Device tab in the web console) and
set taps back to `single` to restore one-press behaviour.

## A write-capable standalone mode refuses to arm

`autoclone`, `read_replay`, and `gdb_gateway` write to a target card, slot,
or flash, and refuse to arm without `--opt-in` on `standalone set-mode`. A
red double-flash on arm means exactly this.

## The web console says "Not connected"

Click **Connect** again — the BLE GATT link dropped. If reconnects keep
failing, check **Reconnect automatically** is on, or try a full browser
reload. Web Bluetooth needs Chrome or Edge (desktop or Android) — Safari and
Firefox don't support it.

## `hw gdb` commands say "not in RSP mode"

Run `hw gdb enter` first. See [GDB Gateway](GDB-Gateway).

## A `hw gdb` command in the web console just hangs with no output

Almost always `hw gdb continue` sitting on a breakpoint that will never fire
(see [GDB Gateway § Picking a breakpoint
address](GDB-Gateway#picking-a-breakpoint-address)) — every later `hw gdb`
command queues silently behind it. Reload the page rather than waiting out
the timeout.

## I bricked the device / it won't boot

Start at
[RECOVERING-A-BRICKED-DEVICE.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/RECOVERING-A-BRICKED-DEVICE.md).
You don't need to re-flash the bootloader to recover to stock — see
[Building & Flashing § Reverting to stock](Building-and-Flashing#reverting-to-stock).

## Where's the full command list?

[docs/command.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/command.md)
— auto-generated from the live CLI parser, every flag and default included.

## I have a question this wiki doesn't answer

For general ChameleonUltra usage (not fork-specific), check the
[upstream wiki](https://github.com/RfidResearchGroup/ChameleonUltra/wiki)
first. Otherwise, open an issue on
[cylin577/ChameleonUltra](https://github.com/cylin577/ChameleonUltra).
