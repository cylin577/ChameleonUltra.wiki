# LED States

Every LED behaviour in Phreakbyte firmware, straight from the source — what
lights up, in which colour, and **which code path triggers it, when**. If it
isn't listed here, the firmware never drives it.

## The hardware

| LED | Count | Purpose |
|-----|:-:|---------|
| Slot LEDs `LED_1`…`LED_8` | 8 | One per emulation slot; light by index |
| Colour lines `LED_R`/`LED_G`/`LED_B` | 3 | **Shared** RGB backlight for all 8 slot LEDs — one colour system-wide at a time |
| Field LED `LED_FIELD` | 1 | Lit while any HF/LF field is driven (reader *or* emulation) |
| Bootloader pair `LED_4`/`LED_5` | 2 | Alternating flash in the bootloader/DFU only (see [Bootloader](#bootloader--dfu)) |

- **Active-low.** A pin **cleared** turns its channel on (`LED_G` clear →
  green element on). Anode pins (`LED_1`…`LED_8`) **set** lights the LED.
  `LED_FIELD` cleared = field light on.
- **One colour at a time.** The slot LEDs can't show different hues. The two
  independent dimensions are: *which* LEDs are lit, and the *one* shared hue.
- **7 colours** (`chameleon_rgb_type_t`): RED (R), GREEN (G), BLUE (B),
  MAGENTA (R+B), YELLOW (R+G), CYAN (G+B), WHITE (R+G+B).

Lite builds: emulation (HF + LF) and everything in §2 / §4's emulation rows
apply. The reader paths (HF RC522, LF 125 kHz), MIFARE key-recovery, and
DESFire (MAGENTA) are Ultra-only.

## 1 · Static slot colour coding

`get_color_by_slot()` (rfid_main.c) decides the hue for the currently lit
slot LED (and for animations):

| Slot contents | Colour |
|---|---|
| Tag types defined for HF **and** LF, both enabled | **RED** (dual) |
| HF slot type defined, HF enabled | **GREEN** |
| Anything else — LF-only, LF defined-but-disabled, empty/undefined slot | **BLUE** |
| Slot type is DESFire EV1/EV2/EV3 (Ultra only) | **MAGENTA** |

The fall-through to BLUE for empty or fully-disabled slots is real — an
"empty" slot does not show "unknown", it shows blue.

## 2 · Boot and wake

The boot path is `check_wakeup_src()` (app_main.c). Which animation runs is
set by `hw settings animation` (FULL=0, MINIMAL=1, SYMMETRIC=3, NONE=2;
factory default FULL).

| Wake reason | What the LEDs do |
|---|---|
| **First power** (no reset reason) | FULL: R/G/B full-board sweep in sequence · MINIMAL: three segment sweeps (R 0→2, G 2→5, B 5→7) · SYMMETRIC: symmetric_out(RED), symmetric_in(GREEN), symmetric_out(BLUE) · NONE: nothing. Then the slot colour is set and the slot's LED is lit. |
| **Button wake** | FULL: sweep in from the slot toward both ends, twice, then settle sweep · MINIMAL: one sweep from slot to edge · SYMMETRIC: symmetric_out(slot colour) · NONE: plain colour set. Slot LED ends solid in slot colour; sleep timer starts (`hw settings sleeptimeout`). |
| **HF field wake** (NFC field present on boot) | Field LED ON; hue forced **GREEN**; FULL: one sweep toward the slot · SYMMETRIC: symmetric_out · else: plain. Slot LED ends solid. Emulation resumes. |
| **LF field wake** | Same, hue forced **BLUE**. Field LED ON. |
| **USB (VBUS) wake** | No slot animation — BLE starts advertising, no hibernation; the USB runtime path below takes over. |
| **LF field strong at power-off time** | Device *resets* instead of hibernating (LF can't wake S-OFF reliably); on reset the LF-wake row above applies. |

**Field LED at boot:** on both field-wake rows only. USB/button wakes leave it
off.

## 3 · The SoftDevice assert path

On a SoftDevice assert, `assert_nrf_callback()` hands off to the standard
Nordic error handler — it **does not touch the LEDs**; the display just
freezes in whatever state it was in.

## 4 · Runtime

### Slot switch (buttons or `hw slot set`)

`apply_slot_change()` → `rgb_marquee_slot_switch()`: the **old** slot LED is
faded out stepwise (PWM, ~100 steps) while the **new** one fades in; ends with
the new slot's LED solid in the new slot's hue. Host-initiated slot switches
and the automatic switch after disabling a slot (`hw slot … disable` leaving
nothing enabled in the other band → hue **MAGENTA**) go through the same path.

### HF emulation (card on field)

`nfc_tag_14a_event_callback()` (nfc_14a.c) on `FIELD_DETECTED` / each
`RX_FRAMEEND`: hue **GREEN**, field LED ON, USB light effects disabled. On
`FIELD_LOST`: field LED OFF — **the hue is not restored** (see quirks). The
slot LED keeps whatever hue was last set.

### LF emulation

`lpcomp_event_handler` (lf_tag_em.c) on field rise: hue **BLUE**, field LED
ON. On field loss (`lf_field_lost()` via `EVT_END_SEQ0`): field LED OFF — hue
again **not** restored.

### HF reader (RC522, Ultra only)

`pcd_14a_reader_antenna_on()` clears the field LED on;
`pcd_14a_reader_antenna_off()` sets it off. Applies to every `hf 14a …` /
`hf mf …` command that opens the antenna.

### LF reader / 125 kHz broadcast (Ultra only)

`start_lf_125khz_radio()` / `stop_lf_125khz_radio()` (lf_125khz_radio.c): same
ON/OFF pair for any `lf …` command that holds the field open.

### MIFARE key-recovery attacks (darkside / nested / hardnested…)

Ultra only (reader hardware). `mf1_toolbox.c` sets hue **GREEN** and **clears
all 8 slot LEDs** — the strip goes dark during the attack.

### Slot disable leaving nothing enabled

`cmd_processor_slot_data_config_save` / the slot-enable command: if the slot
being disabled has no other sense type enabled either, hue **MAGENTA** is set
(no LED index change).

### Field generator (button bound to FIELDGEN)

Ultra only. All 8 slot LEDs ON, **rainbow cycle** — hue steps through
RED → YELLOW → GREEN → CYAN → BLUE → MAGENTA every ~100 ms
(`field_generator_rainbow_loop()`, Ultra builds only). Sleep timer is
suspended; turning it off restores the normal slot indication and restarts
the hibernation timer.

### Battery display (button bound to BATTERY)

`show_battery()` (app_main.c). If no battery sample has arrived yet (fresh
boot, within the first seconds): **all LEDs blink red** 100 ms on / 100 ms off
until the first reading lands. Otherwise: hue **CYAN**, LEDs filled from
`LED_1` upward — `n = floor(pct × 2 / 25)` LEDs lit (full battery lights
8). Stays until slot change, sleep timeout, or power cycle.

### USB power present, CDC port **open**

`blink_usb_led_status()` + `rgb_marquee_usb_open_sweep()` /
`rgb_marquee_usb_open_symmetric()`: a 4-LED "dragon tail" window sweeps across
the strip in the slot's hue; the window wraps and dims toward the tail
(PWM). If `hw settings animation` is SYMMETRIC, the open animation is the
symmetric variant instead. **NONE is not honoured on this path — a NONE
setting still plays the sweep** (the NONE branch exists only on the boot /
power-off paths — looks like an oversight).

### USB power present, CDC port **closed** ("charging" display)

`rgb_marquee_usb_idle()` (rgb_marquee.c): the **middle four** slot LEDs
(LED_3…LED_6) breathe up and down (~0→99 PWM, 25 ms steps) in a random hue per
cycle, changed after each full breathe. WHITE is excluded from the random
draw. All other LEDs stay dark.

### Button pressed during USB

Any button press sets `g_usb_led_marquee_enable = false` → the marquee stops
and the plain slot indication is shown. The marquee re-enables on the next
USB port close or USB power-detect event.

### USB unplugged

Animation stops (`rgb_marquee_stop()`), hue = slot colour, slot LED restored.

## 5 · Idle → hibernation

When the sleep timer expires (`system_off_enter()`, app_main.c):

1. All slot LEDs cleared.
2. Power-off animation in the slot's hue, per `hw settings animation`:
   FULL: sweep from the slot outward + three progressively dimmer
   (75→50→25→0) sweep passes · MINIMAL: a single sweep across the board ·
   SYMMETRIC: `symmetric_in()` from both edges toward centre · NONE: nothing.
3. All LEDs cleared, device hibernates; only a field or button (or USB)
   wakes it.

If the sleep is intercepted (button/timer cancellation mid-animation), the
device aborts power-off: LEDs all cleared, slot indication restored, sleep
timer re-armed. Hibernation LED state: **everything off**.

### Low-battery shutdown

`percentage_batt_lvl == 0` and no standalone mode armed →
`g_is_low_battery_shutdown` → instead of the normal sequence, **LED_1 blinks
RED 4 times** (100 ms on / 100 ms off, hue RED), then everything goes dark and
the device shuts down.

## 6 · Standalone modes

Arming UX is the strongest LED language the device has. Trigger: both
buttons (short / long / very-long), or a single button bound to
`STANDALONE_TOGGLE` / `STANDALONE_ACTION` / `STANDALONE_CLEAR` (see
[Standalone Modes](Standalone-Modes#single-button-alternative-clones-or-if-ab-resets-the-device)).

**Per-mode armed hue** (`m_palette`, standalone_led.c). RED is reserved for
error/deny feedback; modes that "want" red use WHITE instead:

| Mode | Armed hue | Mode | Armed hue |
|---|---|---|---|
| `AUTOCLONE` | BLUE | `DICT_CHECK` | WHITE |
| `READ_REPLAY` | CYAN | `RELAY` | BLUE |
| `AUTHTRACE` | MAGENTA | `HF14A_TAP_SNIFF` | GREEN |
| `SLOT_CYCLE` | YELLOW | `NFC_CANARY` | WHITE |
| `EMUL_TRACE` | CYAN | `GDB_GATEWAY` | GREEN |
| `FIDO2` | MAGENTA | | |

(`DISABLED` is WHITE but never shown — it's the no-op exit state.) While FIDO2
is armed (Ultra only), the magenta strip stays lit across user-presence /
verification button presses and slot changes; it clears on disarm.

**Feedback effects** (all blocking, all via `standalone_feedback()`):

| Effect | Appearance | When |
|---|---|---|
| `SL_FB_ARMED` | Mode-hue sweep left→right, 25 ms per LED, ends solid | Arm succeeds (`transition_arm`) |
| `SL_FB_DISARMED` | Reverse sweep right→left, 20 ms per LED, ends all off | Disarm (`transition_disarm`) |
| `SL_FB_DENIED` | **RED ×2** flash (100 ms on / 100 ms off) | Arm without required `--opt-in` |
| `SL_FB_SUCCESS` | **GREEN ×3** (70/70 ms), then restore solid armed state | Mode action OK |
| `SL_FB_ERROR` | **RED ×3**, then restore solid armed state | Mode action failed / `on_enter` failed |
| `SL_FB_BUSY_START` | Mode-hue wave out, ends solid | Long operation started |
| `SL_FB_BUSY_END` | Mode-hue wave back in, ends solid | Long operation finished |

- Restore after SUCCESS/ERROR = all 8 LEDs, hue = mode colour.
- The "both buttons very-long" (discard results) gesture has **no dedicated
  pattern** — each mode reports its own SUCCESS/ERROR.
- `--quiet-led` on `standalone set-mode nfc_canary` sets `LED_QUIET`, which
  suppresses the canary's ERROR/SUCCESS flashes on detection; it is the only
  consumer of that flag.

## 7 · Bootloader / DFU

While the app is flashed (serial/BLE DFU, or first-time install), the
bootloader alternates **LED_4 and LED_5** and blinks **both in one hue** —
the hue encodes DFU state (`dfu_observer`, bootloader/main.c):

| State | Colour | Blink (LED_4/LED_5 alternate) |
|---|---|---|
| DFU initialised — idle, failed, aborted | **RED** (`RGB_RED`) | slow, 250 ms |
| Transport activated (host connected / DFU channel up) | **GREEN** | medium, 150 ms |
| Update in progress | **BLUE** | fast, 50 ms |

Times come from `nrfx_systick_test(..., 250000 / 150000 / 50000)` in
microseconds. Other slot LEDs and the field LED are unused by the DFU path.

## 8 · The watchdog bark (app hung) — red strobe, then dead

`bl_egg_play()` (bootloader/src/bl_egg.c) is the LED sequence you get when
the app never comes back normally. Two triggers:

1. **Watchdog reset** — the bootloader started a 10 s watchdog just before
   jumping to the app (`bl_recovery_arm_wdt()`); if the app hangs/crashes it
   fires and the bootloader sees `RESETREAS_DOG` (`bl_recovery_wdt_reset_consume()`).
2. **Button B (`BUTTON_1`) held at boot** — the legacy recovery entry.

Sequence (all 8 slot LEDs, current-managed in halves):

1. **2× red comet sweep** — one LED at a time, left→right, then right→left.
2. **3× red "bark"** — odd LEDs (`0x55`, incl. LED_1) light 80 ms, then even
   LEDs (`0xAA`, incl. LED_8) light 80 ms, then all off 60 ms. The two
   groups **never overlap**; the outer LEDs lead their group.
3. **~1.2 s green pattern** — LEDs lit per the bootloader version bits
   (`g_bl_info.version & 0xFF`).
4. **All LEDs off — permanently** (if no USB is connected). On a watchdog
   reset the bootloader takes it as "app hung, get ready to be reflashed"
   (same handling as B held at boot) and waits in DFU mode forever; the
   red/green DFU flash only runs once DFU activity begins.

**Why you see it "whenever the LF board isn't connected":** with the LF
front-end missing, the comparator input (`LF_RSSI`) floats,
`is_lf_field_exists()` reads "field present" continuously, the app storms
LF-emulation until the 10 s watchdog trips, the bootloader barks, and the
device parks itself in DFU limbo — it looks shut down and never boots again
until you plug in USB and flash it.

**What to do:** plug in USB — the device enumerates as a UF2 drive (watchdog
reset implies UF2 mode + MSC) or serial DFU (B held) — and reflash. To get the
log of *why* it hung, read `LOG.TXT` on the UF2 drive (or `hw log` once
booting): look for `boot:` lines and the reset reason around the hang.

Note this is unrelated to the app's own LED code — `hw settings animation`
has no effect on it.

## 9 · Quirks and footguns

1. **Emulation colour sticks.** Field loss does not restore slot hue — it
   stays GREEN (HF) / BLUE (LF) until the next slot switch, USB event,
   button press, or hibernation.
2. **Empty slot = blue.** `get_color_by_slot()` falls through to BLUE for
   undefined/fully-disabled slots; there is no "nothing configured" colour.
3. **NONE is ignored on the USB-connected animation path** — it still sweeps.
4. **Single shared hue.** You can never light slot 2 green while slot 5 is
   blue; hues are global, only on/off is per-slot.
5. **Field LED says nothing about direction.** Reader active and reader
   absent are both just "field LED lit" (shared by emulation and reader,
   HF and LF).
6. **RED is a system colour, not a slot colour.** No slot ever legitimately
   shows red unless it's dual-frequency or the device is showing an error.
7. **DESFire magenta is Ultra-only** (Lite can't emulate DESFire).
8. **Random USB-idle hue never picks WHITE**, and only re-rolls after a full
   breathe cycle.
9. **During MIFARE attacks the strip goes dark** — not off, just all
   `pin_clear()` on the anodes with hue GREEN set.
10. **Low battery shows on LED_1 only** — the rest of the strip stays dark.
11. **The red strobe that ends dark is the watchdog bark** — B held at boot
    or a hung app (see §8). If it happens at every power-off with no LF
    board attached, the app is dying on the floating LF comparator; reflash
    over USB and report it.
12. **Green after the red strobe is normal** — it's the bootloader version
    pattern, not a status of the flash.

## Code pointers (for maintainers)

| Path | What to read |
|---|---|
| `firmware/common/hw_connect.c` | `set_slot_light_color()` — the shared RGB mux |
| `firmware/application/src/rgb_marquee.c` | USB sweep / idle / slot-switch / power-off animations |
| `firmware/application/src/rfid_main.c` | `light_up_by_slot()`, `get_color_by_slot()` |
| `firmware/application/src/app_main.c` | `check_wakeup_src()`, `system_off_enter()`, `show_battery()`, `blink_usb_led_status()`, (`field_generator_rainbow_loop()` for field-generator cycling) |
| `firmware/application/src/rfid/nfctag/hf/nfc_14a.c` | HF FIELD_DETECTED / FIELD_LOST / RX_FRAMEEND |
| `firmware/application/src/rfid/nfctag/lf/lf_tag_em.c` | LF field rise / `lf_field_lost()` |
| `firmware/application/src/rfid/reader/hf/rc522.c`, `.../lf_125khz_radio.c` | Reader field LED ON/OFF |
| `firmware/application/src/standalone_led.c` | The standalone feedback vocabulary and per-mode palette |
| `firmware/application/src/app_standalone.c` | `transition_arm()` / `transition_disarm()` → SL_FB_ARMED / DISARMED / DENIED |
| `firmware/bootloader/src/main.c` | `flash_led()`, `dfu_observer()` — DFU LED pair |
| `firmware/bootloader/src/bl_egg.c` | `bl_egg_play()` — the watchdog bark / B-at-boot red strobe |
| `firmware/bootloader/src/bl_recovery.c` | `bl_recovery_arm_wdt()`, `bl_recovery_wdt_reset_consume()` |
