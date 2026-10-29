# Building & Flashing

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
[flashing-and-bootloader.md](https://github.com/nieldk/chameleonultra/blob/main/docs/flashing-and-bootloader.md).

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
[UF2_INSTALL.md](https://github.com/nieldk/chameleonultra/blob/main/firmware/tools/UF2_INSTALL.md)
to get the UF2 bootloader on first.

## Reverting to stock

You don't need to change the bootloader to run stock firmware — this fork's
bootloader is a superset of the stock one and still speaks stock serial/BLE
DFU. Enter serial DFU (hold button B, plug in USB) and push the upstream app
zip with `nrfutil` or any stock DFU flasher. Full steps:
[RECOVERY_BUILD.md](https://github.com/nieldk/chameleonultra/blob/main/firmware/tools/RECOVERY_BUILD.md).

## Recovering a bricked device

If something goes wrong mid-flash:
[RECOVERING-A-BRICKED-DEVICE.md](https://github.com/nieldk/chameleonultra/blob/main/docs/RECOVERING-A-BRICKED-DEVICE.md).

## Versioning

Device version is derived by hand (not from git tags), so builds are
reproducible from a source tarball or a shallow clone with no tags.
`hw version` reports the application firmware version; `hw blver` reports the
bootloader version. Full breakdown:
[versioning.md](https://github.com/nieldk/chameleonultra/blob/main/docs/versioning.md).

## Persistent debug log

The firmware keeps a ring buffer of debug output on flash
(`hw log`, or `LOG.TXT` on the UF2 drive) — useful when something goes wrong
with no host attached to watch it happen. Details:
[debug-log.md](https://github.com/nieldk/chameleonultra/blob/main/docs/debug-log.md).
