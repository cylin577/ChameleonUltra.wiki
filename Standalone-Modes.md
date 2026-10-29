# Standalone Modes

Standalone modes let the ChameleonUltra work **with no host** — no laptop, no
app, just the device and its two buttons. Configure a mode over the CLI once,
**arm** it, then walk away; the device runs it on button presses and saves
results to flash for you to pull back later.

This page is a quick-reference map. The full, authoritative write-up for every
mode — exact config flags, button chords, LED meanings, and worked examples —
lives in-repo:
[standalone_modes/standalone-modes.md](https://github.com/nieldk/chameleonultra/blob/main/firmware/application/src/standalone_modes/standalone-modes.md).

## The pattern every mode follows

1. **Select:** `standalone set-mode <name>`
2. **Configure** (per-mode options): `standalone config <name> [flags]`
3. **Arm:** `standalone trigger`, or **both buttons, long-press**, on the device.
4. **Walk away.** **Both buttons, short** runs one capture/action.
5. **Disarm** to save results: `standalone disarm`, or both-buttons long again.
6. **Retrieve:** `standalone get-result` (over USB/BLE).

`standalone status` shows current mode/armed state/result count.
`standalone ls` lists what's built into *your* firmware — modes are **excluded
by default** to keep the image small, so a mode missing from `ls` just wasn't
built in (see [Enabling modes at build time](#enabling-modes-at-build-time)).

Modes that write to a target card or an emulation slot (`autoclone`,
`read_replay`) refuse to arm unless you pass `--opt-in`. Everything else is
safe by default.

## The modes

| Mode | What it does | Writes? | Lite / Ultra |
|---|---|:-:|:-:|
| `authtrace` | CU acts as a reader; captures every frame of a full HF14A auth against a real card (REQA…ATS, `nt`, `nr‖ar`, `at`). | No | Ultra only |
| `emultrace` | Captures auth traffic from the *reader's* side while CU emulates a card. | No | Lite + Ultra |
| `hf14a-tap-sniff` | Passive HF14A tap sniff — CU listens without responding. | No | Ultra only |
| `nfc-canary` | Reader-field tripwire: alerts (BLE push + on-device) when an unexpected reader field appears. | No | Lite + Ultra |
| `relay` | Two-device BLE relay between a reader and a tag, with WTX choreography. Needs two CUs. | No | Ultra only |
| `slot-cycle` | Rotates through emulation slots on a timer. | No | Lite + Ultra |
| `read_replay` | Reads a presented card now, replays it later from the active slot. | **Yes** — needs `--opt-in` | Ultra only |
| `autoclone` | Auto-senses a presented card and clones it to a gen1a magic card. | **Yes** — needs `--opt-in` | Ultra only |
| `dict-check` | Tries the built-in key dictionary against a presented card, per sector. | No | Ultra only |
| `gdb_gateway` | Turns the active link (USB-CDC or BLE) into a GDB server — memory/flash access and real hardware breakpoints, no SWD probe. See [GDB Gateway](GDB-Gateway). | **Yes** (flash) — needs `--opt-in` | Lite + Ultra |
| `u2f` | FIDO U2F (CTAP1) authenticator over NFC. | No | Lite + Ultra |

## Buttons while armed

| Chord (press both together) | Meaning |
|---|---|
| **Both, short** | Run the mode's action (one capture / advance slot). |
| **Both, long** | Arm ⇄ disarm. |
| **Both, very-long** | Discard all stored results for this mode. |

## LED feedback

| Pattern | Meaning |
|---|---|
| Mode-colour sweep → solid | Armed. |
| Reverse sweep → all off | Disarmed. |
| Green triple-flash | Action succeeded. |
| Red triple-flash | Action failed. |
| Red double-flash | Refused — mode needs `--opt-in`. |
| Brief mode-colour wave | A long operation started/finished. |

## Enabling modes at build time

Every mode is opt-in at build time. Either:

```sh
STANDALONE_AUTHTRACE=1 ./build.sh     # one-off override for a single build
```

or copy
[`firmware/standalone_modes.mk.sample`](https://github.com/nieldk/chameleonultra/blob/main/firmware/standalone_modes.mk.sample)
to `firmware/standalone_modes.mk` (gitignored) and uncomment the ones you
want — every `./build.sh` picks it up automatically from then on. Full
mechanics in
[`CONTRIBUTING STANDALONE.md`](https://github.com/nieldk/chameleonultra/blob/main/firmware/application/src/standalone_modes/CONTRIBUTING%20STANDALONE.md).

`gdb_gateway` has two extra tuning flags — see [GDB Gateway](GDB-Gateway).
