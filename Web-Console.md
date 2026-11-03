# Web Console

<https://sec1.dk/phreakbyte.html> is a full device console for the Phreakbyte
fork that runs entirely in the browser over **Web Bluetooth** — no install,
no drivers. Source: `software/Web/` (`phreakbyte.html`, `canary.js`,
`fullcmd.js`, `terminal.js`), hand-rolled against the Nordic UART BLE
service (not built on `taichunmin/chameleon-ultra.js`).

Requires a browser with Web Bluetooth support — Chrome/Edge on desktop or
Android. Not Safari or Firefox.

## Connecting

Click **Connect** at the top of the page and pick your device from the
browser's picker. Every tab below shares that one connection — connect once,
then switch tabs freely.

- **Reconnect automatically** — reattaches to the same device if the link
  drops.
- **Keep screen on** — useful for long key-recovery attacks or sniffing
  sessions on a phone.
- **Local only / Share this device** — optional remote-session sharing: one
  browser holds the real BLE connection (host) and other browsers (peers)
  join over a WebSocket relay and get full control of every tab. No access
  control — anyone with the join link gets full control, so only share the
  link with people you trust.

## What's in it

The console covers device/slot management, HF14A/MF1, LF, MF0/NTAG, DESFire,
EMV, the standalone-mode menu, and a CLI-grammar terminal — roughly 90 of the
the 218 commands in the full Python CLI, organized into tabs:

- **Standalone** — device control, the standalone-mode workflow (arm,
  trigger, results) for the modes wired into the page.
- **Device** — identity/status, mode, BLE name & pairing, behaviour,
  settings & power, button actions (incl. standalone-bind functions) and
  multi-tap (tap counts 1–5 per button, threshold 50–1000 ms, 10 ms steps;
  requires firmware v2.9.0+), debug log, flash diagnostics.
- **Slots** — slot overview, active slot, type & enable, nickname.
- **HF14A / MF1** — field & scan, anticollision config, one-block
  auth/read/write, key-dictionary attack, live reader-side auth trace,
  emulation data, anti-collision data, emulator behaviour & detection,
  mfkey32 detection log, raw ISO14443A bytes, value-block
  increment/decrement/restore, magic (gen1a-style) auth, ISO14443-4 (T=CL)
  static APDU emulation, key-recovery attacks (offline cracking), HF14A
  sniff.
- **LF** — search/generic, EM410x, HID Prox, ioProx, Viking/PAC/
  Jablotron/Indala/IDTECK, and more.
- **MF0 / NTAG**, **DESFire**, **EMV**, **Other tags**, **Shell** — further
  per-protocol tooling.
- **Terminal** — a CLI-grammar terminal mirroring the Python CLI's command
  tree, including the [GDB Gateway](GDB-Gateway) client (`hw gdb`). Type
  `help` for the live command tree, `Tab` to complete, `↑`/`↓` for history.
  Unimplemented groups say so when you run them rather than silently doing
  nothing — it's a subset of the real CLI, not the whole thing.

Mobile phones are the primary target, so the layout is mobile-first.

## Known gotchas

- **`hw gdb continue` blocks the terminal's RSP channel** until it resolves
  (hit, error, or a 15-minute timeout). Any other `hw gdb` command run while
  it's pending queues silently behind it with no visible output — see
  [GDB Gateway § Picking a breakpoint address](GDB-Gateway#picking-a-breakpoint-address)
  for why this usually means a bad breakpoint pick, and reload the page to
  clear a stuck session rather than waiting out the timeout.
- `hw gdb exit` only leaves RSP mode on the terminal side — it does **not**
  free a stuck `continue`, since that's a separate client-side lock.

## Hosting

Hosted on simply.com (static hosting only — no persistent processes or
listening ports). The remote-session relay runs separately on Cloudflare
Workers/Durable Objects, since it needs a host that supports long-lived
WebSockets.
