# Standalone Modes

Standalone modes let the ChameleonUltra work **with no host** — no laptop, no
app, just the device and its two buttons. Configure a mode over the CLI once,
**arm** it, then walk away; the device runs it on button presses and saves
results to flash for you to pull back later.

This page is a quick-reference map. The full, authoritative write-up for every
mode — exact config flags, button chords, LED meanings, and worked examples —
lives in-repo:
[standalone_modes/standalone-modes.md](https://github.com/cylin577/ChameleonUltra/blob/main/firmware/application/src/standalone_modes/standalone-modes.md).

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

### Single-button alternative (clones, or if A+B resets the device)

On some clones pressing A and B together triggers a hardware reset, so the
chords above can't be used. Each chord action can instead be bound to one
button with `hw settings btnpress` — short and long press of A and B are set
separately:

| Function | Same as | Use |
|----------|---------|-----|
| `STANDALONE_TOGGLE` | A+B long | arm / disarm |
| `STANDALONE_ACTION` | A+B short | run the armed mode |
| `STANDALONE_CLEAR`  | A+B very long | discard stored results |
| `STANDALONE_DISARM` | (disarm only) | disarm |

Example — keep the slot buttons as-is and put the standalone actions on the
long presses:

```
hw settings btnpress -a -l -f STANDALONE_TOGGLE   # A long: arm / disarm
hw settings btnpress -b -l -f STANDALONE_ACTION   # B long: run
hw settings store
```

The functions do nothing while no standalone mode is selected. A button bound
to one of them no longer does its previous job (slot cycling, battery, clone),
so rebind it when you stop using standalone modes.

## LED feedback

| Pattern | Meaning |
|---|---|
| Mode-colour sweep → solid | Armed. |
| Reverse sweep → all off | Disarmed. |
| Green triple-flash | Action succeeded. |
| Red triple-flash | Action failed. |
| Red double-flash | Refused — mode needs `--opt-in`. |
| Brief mode-colour wave | A long operation started/finished. |

Full cross-reference of every LED combination (boot, wake, USB, DFU,
hibernation, per-mode hues): [LED States](LED-States).

## Enabling modes at build time

Every mode is opt-in at build time. Either:

```sh
STANDALONE_AUTHTRACE=1 ./build.sh     # one-off override for a single build
```

or copy
[`firmware/standalone_modes.mk.sample`](https://github.com/cylin577/ChameleonUltra/blob/main/firmware/standalone_modes.mk.sample)
to `firmware/standalone_modes.mk` (gitignored) and uncomment the ones you
want — every `./build.sh` picks it up automatically from then on. Full
mechanics in
[`CONTRIBUTING STANDALONE.md`](https://github.com/cylin577/ChameleonUltra/blob/main/firmware/application/src/standalone_modes/CONTRIBUTING%20STANDALONE.md).

`gdb_gateway` has two extra tuning flags — see [GDB Gateway](GDB-Gateway).

### Prebuilt standalone images

Releases attach `ultra-standalone-*` / `lite-standalone-*` images alongside the
regular ones. They are a RAM-fitted subset, not every mode — build your own if
you need something else:

- **Ultra standalone:** `authtrace`, `emultrace`, `slot-cycle`, `nfc-canary`,
  `hf14a-tap-sniff`, `read_replay`, `u2f`
- **Lite standalone:** `emultrace`, `slot-cycle`, `nfc-canary`, `gdb_gateway`,
  `u2f`

(Dropped for RAM: ultra — `relay`, `autoclone`, `dict-check`, `gdb_gateway`;
lite — `authtrace`, `hf14a-tap-sniff`, `autoclone`, `dict-check`, `read_replay`,
`relay`.) Latest images: [releases](https://github.com/cylin577/ChameleonUltra/releases).
