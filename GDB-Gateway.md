# GDB Gateway

The `gdb_gateway` standalone mode is the odd one out: instead of running
host-less, it turns the device's active link — USB-CDC or BLE (Nordic UART),
whichever is up — into a **GDB server**. While armed, that link speaks the
GDB Remote Serial Protocol (RSP) instead of the normal CLI, so you get real
memory/flash access and (by default) real hardware breakpoints and stepping,
with **no SWD probe and no wires**.

Source: `firmware/application/src/standalone_modes/mode_gdb_gateway.c` and
`firmware/application/src/utils/gdb_rsp.c`. The full, line-level writeup —
monitor commands, the flash write window, build flags — lives in-repo:
[standalone-modes.md § gdb_gateway](https://github.com/cylin577/ChameleonUltra/blob/main/firmware/application/src/standalone_modes/standalone-modes.md#gdb_gateway--gdb-memoryflash-gateway-over-usb-or-ble-lite--ultra).
This page covers the same ground with the practical workflow up front.

## What you get

- **Memory read/write**, any address: RAM, the whole 1 MB flash, peripherals, UICR.
- **Flash programming**, confined to `0xC7000`–`0x100000` (FDS, bootloader,
  settings) unless you lower the floor — see [Safety](#safety) below.
- **Up to 6 hardware breakpoints** and **4 watchpoints** (Cortex-M4 FPB/DWT),
  register capture on halt, and software single-step built on the same
  breakpoint mechanism (`step`/`next`/`stepi` in real gdb).
- **A Thumb/Thumb-2 disassembler**, both in real gdb (built-in) and in the
  browser client (see below).

Build-time flag `GDB_GATEWAY_EXEC` (default `1`) gates execution control; set
it to `0` for a smaller memory/flash-only gateway if you don't need
breakpoints.

### What it can't do

- **Can't break inside the SoftDevice or high-priority ISRs** — the debug
  monitor sits below them so the link and radio keep running while you're
  stopped.
- **Not a true halt** — higher-priority interrupts keep executing at a
  breakpoint.
- **No async interrupt** (gdb Ctrl-C) — stopping the target has to come
  through the same USB/BLE RSP path you're using to talk to it, so you stop a
  *running* target by hitting a breakpoint, not by interrupting one.
- **No hardware single-step** — resuming for one instruction would let a
  USB/SoftDevice interrupt escape the step and drop the link, so stepping is
  software: temporary breakpoints + continue, using 1–2 FPB slots while
  stepping.
- Only works with **no SWD debugger attached** at the same time.

## Arming it

```
standalone set-mode gdb_gateway --opt-in   # can program flash -- --opt-in required
```

Then arm either from the CLI (`standalone trigger`) or on-device
(both-buttons, long-press — green LED). Either way the active link is now
RSP, so disconnect/exit the CLI (or, over BLE, disconnect the terminal) first.

## Connecting with real gdb

```sh
# USB
arm-none-eabi-gdb -ex 'target remote /dev/ttyACM0'

# BLE -- gdb has no BLE transport of its own, so bridge it to TCP:
python3 software/script/gdb_ble_bridge.py
arm-none-eabi-gdb -ex 'target remote localhost:3333'
```

```
(gdb) dump memory flash.bin 0x0 0x100000      # full-chip dump
(gdb) restore blob.bin binary 0x000c7000      # write a non-running region
```

For big transfers, `set remotetimeout 60` in gdb — reads feed the watchdog so
a long scan won't reset the device, but gdb's own client-side timeout can
still trip on a slow BLE link.

**Transfer speed:** over USB the CDC link is bulk, so reads are bounded by
RSP round-trips, not line rate. Over BLE, each round-trip is also capped by
the negotiated ATT MTU — fine for register/memory pokes, painful for a
full-chip dump. `GDB_GATEWAY_PKT` (default `0x200`) sets the advertised RSP
PacketSize; raising it (e.g. `0x800`) moves more per USB round-trip for a few
KB more RAM — it does **not** help the BLE MTU ceiling.

Disarm with both-buttons long again, `standalone disarm`, or `monitor reset`
(reboots the device; it comes back up disarmed).

## Monitor commands

Served over the same link as `monitor <cmd>` in gdb, or `hw gdb monitor <cmd>`
in the browser terminal:

- `help` — list the commands.
- `info` — current flash write window (shows `[app unlocked]` when lowered),
  and (with `GDB_GATEWAY_EXEC`) exec state, free breakpoint/watchpoint
  counts, halted/running.
- `unlock-app` — lowers the write floor to the app base (`0x27000`) for
  targeted patches to idle pages. **Danger:** erasing/writing a page the
  running app, SoftDevice, or this monitor executes from hardfaults the
  device (flash is single-bank, the CPU stalls during NVMC write/erase). A
  full app `load` from the running app cannot work this way — use UF2/DFU.
  Resets to the default floor on every arm.
- `lock` — restore the default `0xC7000` write floor.
- `reset` — reboot the device.

## Safety

**Reads are unrestricted.** **Writes are confined to `0xC7000`–`0x100000`**
by default; anything below that — MBR, SoftDevice, or the running
application — is refused with gdb error `E02`, so a `load` of the app over
itself fails cleanly instead of crashing the device. Writes still go through
the SoftDevice and are subject to ACL, so an ACL-locked region returns `E01`.
`monitor unlock-app` exists for deliberate, targeted patches outside that
window — know what page you're touching before you use it.

## The browser client (`hw gdb` in phreakbyte.html)

<https://sec1.dk/phreakbyte.html>'s Terminal tab has a small RSP client built
straight into the page (`canary.js`/`terminal.js`) — BLE users get `hw gdb`
without installing `arm-none-eabi-gdb` or running the bridge script:

```
hw gdb arm              # select + arm gdb_gateway (same path as a both-buttons long-press)
hw gdb enter             # switch this terminal into raw RSP mode
hw gdb mem-read <addr> <len>
hw gdb mem-write <addr> <hex-bytes>
hw gdb flash-erase <addr> <len>
hw gdb flash-write <addr> <hex-bytes>
hw gdb monitor <cmd>
hw gdb break <addr>      # set a hardware breakpoint (FPB, up to 6 live)
hw gdb unbreak <addr>
hw gdb continue          # resume/run; blocks until a breakpoint fires
hw gdb regs              # r0-r15 + xPSR -- all-zero while running, real once halted
hw gdb disassemble <addr> [count]   # Thumb/Thumb-2 disassembly, in-browser
hw gdb exit               # leave RSP mode (device stays armed)
hw gdb disarm
```

This mirrors real gdb's `Z`/`z`/`c`/`g`/`m` RSP packets against the same
firmware execution-control path described above, including a self-contained
Thumb/Thumb-2 disassembler (verified instruction-for-instruction against
Capstone on real compiled firmware). There's still no single-step from the
browser client — for `step`/`next`, use real gdb via USB or the BLE bridge.

### Picking a breakpoint address

Resolve a real address from your own build, not from memory:

```sh
arm-none-eabi-nm firmware/objects/application.out | grep <function>
```

(`application.out` only exists after `./build.sh` or `make` in
`firmware/application/`.)

Avoid two kinds of bad picks:

- **`static` functions called from only one place** are often fully inlined
  by the optimizer — no symbol survives for `nm` to find. Prefer an
  externally-linked function in its own translation unit.
- **Anything reachable from `gdb_rsp.c`'s own dispatch loop** (the function
  that parses the RSP byte stream of your *own* debug session) is
  self-defeating: the breakpoint can trip on the very bytes of the `continue`
  request you just sent, before the firmware ever gets to send back the stop
  reply — `continue` then hangs until its timeout, and the web terminal's
  single in-flight RSP channel means every later `hw gdb` command queues
  silently behind it with no visible output. A function the main superloop
  calls that `gdb_rsp.c` never touches (e.g. something in `data_frame_process`
  or a reader/standalone-mode tick) is a safe pick.

If a `continue` genuinely hangs, the in-browser client's lock has no cancel —
reload the page rather than waiting out the timeout.
