# Building & Flashing

## Prebuilt releases

Every [release](https://github.com/cylin577/ChameleonUltra/releases) attaches
20 firmware artifacts (5 per build × 4 builds: ultra/lite × regular/standalone)
plus the 2 source archives — 22 files in total, listed in a downloads table at
the bottom of each release's notes:

- `*-application.uf2` — drag-and-drop app update (the usual path)
- `*-dfu-app.zip` — app-only signed DFU package
- `*-dfu-full.zip` — SoftDevice + bootloader + app, one DFU pass
- `*-dfu-bl.zip` — SoftDevice + bootloader only (first install over serial DFU)
- `*-fullimage.uf2` — whole image for an external programmer / SWD
- `*-standalone-*` — the same five, with a RAM-fitted subset of standalone
  modes prebuilt (see [Standalone Modes § Prebuilt standalone images](Standalone-Modes#prebuilt-standalone-images))

## Build from source

```sh
cd firmware
./build.sh
```

Standalone modes are excluded by default to keep the image small — opt in to
the ones you want (see [Standalone Modes § Enabling modes at build
time](Standalone-Modes#enabling-modes-at-build-time)) before building.

## Flashing

```sh
./flash-uf2-app.sh
```

flashes the application over the **UF2** mass-storage path — no `nrfutil`,
no signed packages, no driver install. Other scripts remain available for
other workflows:

- `flash-dfu-app.sh` / `flash-dfu-full.sh` — signed-DFU paths (serial/BLE).
- `flash-dfu-sdbl.sh` — SoftDevice + bootloader via signed DFU.

Full flash-map and write-window details:
[flashing-and-bootloader.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/flashing-and-bootloader.md).

### Full flash: bootloader + app (no SD step)

```bash
mkdir -p /tmp/cu && unzip -o ultra-dfu-bl.zip bootloader.bin -d /tmp/cu && unzip -o ultra-dfu-app.zip application.bin -d /tmp/cu
hw bl push -y /tmp/cu/bootloader.bin
# wait ~5s
hw connect
hw flash /tmp/cu/application.bin
```

If you built locally with `./build.sh`, use `firmware/objects/bootloader.hex` and `firmware/objects/application.hex` instead — both commands accept `.hex` directly.

Download `ultra-dfu-bl.zip` and `ultra-dfu-app.zip` from the nightly release, extract the `.bin` files, then use the commands above; local-build users can pass `firmware/objects/bootloader.hex` and `firmware/objects/application.hex` instead.

Before skipping the SoftDevice, confirm the package SD matches the device's SoftDevice (this release uses S140 7.2.0, FWID `0x0100`). If the signed full ZIP is refused or DFU reports `0x0C`, use the two raw-image stages above instead. `hw bl push` has no power-loss journaling: keep power connected until the device resets.

See `docs/flashing-and-bootloader.md` in the repo for the canonical version.

### Flash map

```
0x00000 - 0x27000   SoftDevice (S140)
0x27000 - 0xB0000   Application     <- UF2 writes only [0x27000, 0xF3000)
0xB0000 - 0xBF000   Bootloader staging (hw bl push)
0xBF000 - 0xC7000   Debug log ring
0xC7000 - 0xF3000   FDS
0xF3000 - 0xFE000   Bootloader (44 KB)
0xFE000 - 0xFF000   MBR params
0xFF000 - 0x100000  Bootloader / DFU settings
```

The UF2 transport hard-guards writes to the application region only
(`[0x27000, 0xF3000)`) — this is also the boundary the [GDB
Gateway](GDB-Gateway)'s own flash-write safety gate is built around.

## First-time install

If the device is still on stock firmware, follow
[UF2_INSTALL.md](https://github.com/cylin577/ChameleonUltra/blob/main/firmware/tools/UF2_INSTALL.md)
to get the UF2 bootloader on first.

## Reverting to stock

You don't need to change the bootloader to run stock firmware — this fork's
bootloader is a superset of the stock one and still speaks stock serial/BLE
DFU. Enter serial DFU (hold button B, plug in USB) and push the upstream app
zip with `nrfutil` or any stock DFU flasher. Full steps:
[RECOVERY_BUILD.md](https://github.com/cylin577/ChameleonUltra/blob/main/firmware/tools/RECOVERY_BUILD.md).

## Recovering a bricked device

If something goes wrong mid-flash:
[RECOVERING-A-BRICKED-DEVICE.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/RECOVERING-A-BRICKED-DEVICE.md).

## Versioning

Device version comes from `git describe` against `v*.*` tags
(`firmware/Makefile.defs`) — the nearest tag sets MAJOR.MINOR[.PATCH], and the
build string `hw version` reports is tag + commits-since-tag + short hash
(e.g. `v2.9.0-14-g1a2b3c4`), so it advances every commit. Builds with no git
history or no reachable tag (tarballs, some CI) fall back to the version
compiled into `Makefile.defs`. Releases are tagged `vMAJOR.MINOR`; `hw blver`
reports the bootloader version. Full breakdown:
[versioning.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/versioning.md).

## Persistent debug log

The firmware keeps a ring buffer of debug output on flash
(`hw log`, or `LOG.TXT` on the UF2 drive) — useful when something goes wrong
with no host attached to watch it happen. Details:
[debug-log.md](https://github.com/cylin577/ChameleonUltra/blob/main/docs/debug-log.md).
