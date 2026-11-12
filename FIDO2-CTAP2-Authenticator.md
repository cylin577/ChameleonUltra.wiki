# FIDO2 / CTAP2 Authenticator (the `u2f` Standalone Mode)

The `u2f` standalone mode is a **full FIDO2 authenticator** with three transports
sharing one transport-independent CTAP2 core:

| Transport | Protocol | Where the code lives |
|-----------|----------|-----------------------|
| **USB** | CTAPHID: 64-byte HID reports on usage page `0xF1D0`, USB interface 2 (endpoints EPIN3 / EPOUT3) | `firmware/application/src/standalone_modes/fido2_hid.c` |
| **BLE** | FIDO GATT service `0xFFFD` (characteristics FFF1–FFF4 + 0x2A28) | `firmware/application/src/standalone_modes/fido2_ble.c` |
| **NFC** | ISO-14443-4 T=CL, `NFCCTAP_MSG` (INS `0x10`) carries a CTAP2 command; U2F applet (AID `A0000006472F0001`, INS `0x01`/`0x02`) remains as CTAP1 fallback | `firmware/application/src/standalone_modes/mode_u2f.c` |
| **Host link** | `DATA_CMD_FIDO2_CTAP` (1067): `u8 ctap_cmd \| u8[] cbor` → `u8 ctap_status \| u8[] response` | `firmware/application/src/app_cmd.c` |

> **Available since v2.14.1.** The v2.14.0 release shipped a standalone build that could not register the BLE GATT service (attribute table too small) and entered a reset loop before the LED animation ran. v2.14.1 fixed this by making the BLE/HID registration non-fatal and sizing the SoftDevice GATT table to 3072 bytes. If you have a v2.14.0 standalone build that won't boot, flash the v2.14.1 standalone artifact over DFU.

---

## Build

The mode is **off by default** (all standalone modes are). Build it with:

```sh
cd firmware/application
make -j CURRENT_DEVICE_TYPE=ultra STANDALONE_U2F=1
```

`CURRENT_DEVICE_TYPE` is `ultra` (default) or `lite`. The build also needs
micro-ecc vendored into `firmware/application/src/crypto/micro-ecc/` — the
whole repository, because `uECC.c` includes its `.h` and `.inc` files.

For a persistent configuration, copy `firmware/standalone_modes.mk.sample` to
`firmware/standalone_modes.mk` and set `STANDALONE_U2F=1` there; the Makefile
picks that file up automatically.

The USB CTAPHID interface needs the USB HID class, so the build also enables
`APP_USBD_HID_ENABLED` / `APP_USBD_HID_GENERIC_ENABLED` in
`firmware/application/src/sdk_config.h`. CDC (the serial CLI) keeps USB
interfaces 0 and 1; the FIDO HID interface is number 2.

---

## Arm it

```sh
standalone set-mode u2f     # no --opt-in needed: the mode writes no tag/slot
```

Then press the **TOGGLE** button to arm it (blue LED). While armed, the
authenticator answers on whichever transport the peer uses. Disarm with the
same button or `standalone disarm`.

Bind a short button press to `STANDALONE_ACTION` as well; that physical press
is the user-presence gesture used by CTAP2:

```sh
hw settings btnpress -b -s -f STANDALONE_ACTION
hw settings store
```

CTAP2 uses `none` attestation, so no key/cert is needed for CTAP2. The CTAP1
`REGISTER` reply does carry an attestation certificate; provision one with:

```sh
firmware/tools/gen_u2f_attestation.sh          # make a P-256 key + cert
hw u2f set-attestation -k att.key -c att.crt   # stored in FDS, survives reboot
```

---

## What CTAP2 works

| Feature | State |
|---------|-------|
| `authenticatorGetInfo` (0x04) | ✅ implemented |
| `authenticatorMakeCredential` (0x01) | ✅ implemented, non-resident, `none` attestation |
| `authenticatorGetAssertion` (0x02) | ✅ implemented, allow-list checked against the handle MAC |
| User verification / client PIN | ❌ not implemented |
| Resident keys (`rk`) | ❌ not implemented (the authenticator reports `rk: false`) |
| `authenticatorReset` (0x07) | ❌ not implemented |
| `authenticatorGetNextAssertion` (0x08) | ❌ not implemented |
| `pinUvAuthProtocols`, `maxMsgSize` | ❌ not reported |
| Packed / basic attestation | ❌ not implemented (`none` only) |

That is the **UV-discouraged, second-factor profile**. WebAuthn sites that insist
on a passkey (UV required) will refuse this authenticator, and that is the
expected answer, not a bug.

`authenticatorMakeCredential` and `authenticatorGetAssertion` require a
physical user-presence gesture. USB and BLE advertise
`KEEPALIVE(UP_NEEDED)` while the request waits; NFC holds the ISO-DEP request
until the gesture arrives. Press the button bound to `STANDALONE_ACTION` once.
The grant expires after 5 seconds and is consumed by one CTAP2 operation.
`authenticatorGetInfo` does not require user presence.

The host CLI/web link is synchronous and cannot carry CTAP KEEPALIVE frames.
Press the physical ACTION button first, then send the MakeCredential or
GetAssertion command within 5 seconds. Without that prior physical grant the
firmware rejects the host request with CTAP status `0x27` (operation denied).
`standalone trigger` may arm the mode from the host, but it deliberately cannot
grant user presence.

---

## Talking to it from the host

The CLI and the web console both drive the same core over the device link.

```sh
hw u2f get-info
```

prints the decoded `authenticatorGetInfo` answer:

```
 - CTAP status: 0x00 (ok)
 - Response:
     1: ['FIDO_2_0', 'U2F_V2']
     3: h'00000000000000000000000000000000'
     4: {'rk': False, 'up': True, 'clientPin': False, 'makeCredUvNotRqd': True}
     9: ['usb', 'nfc', 'ble']
```

`hw u2f ctap` sends an arbitrary CTAP2 command:

```sh
hw u2f ctap --cmd get-info
hw u2f ctap --cmd make-credential --rp-id example.com \
    --client-data-hash 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
hw u2f ctap --cmd get-assertion --rp-id example.com \
    --client-data-hash <64 hex chars> --cred-id <128 hex chars>
hw u2f ctap --cmd get-info --raw a16e636c69656e7444617461486173684100
```

`--raw` replaces the CBOR parameters with raw hex, for commands this CLI does
not wrap yet.

The web console has the same commands in its terminal tab: `hw u2f get-info`
and `hw u2f ctap ...`. The CBOR codec is shared between the Python CLI
(`software/script/fido2_cbor.py`) and the page (`software/Web/fido2_cbor.js`).

The device has to be armed for these commands to do anything: with no armed
transport the firmware answers CTAP status `0x01` (invalid command).

---

## Architecture

```
firmware/application/src/standalone_modes/
  fido2_core.c/.h   transport-independent CTAP2 core: CBOR, SHA-256/HMAC,
                    ECDSA, stateless key wrapping, the request slot
  fido2_hid.c/.h    CTAPHID transport (64-byte reports, INIT/PING/CBOR/CANCEL)
  fido2_ble.c/.h    FIDO GATT 0xFFFD transport (fragmented device data)
  mode_u2f.c        the standalone mode: NFC glue (T=CL), FDS hooks, RNG
```

**Stateless key wrapping, no per-credential flash.** A credential's private
key is derived on the fly:

```
priv = HMAC-SHA256(mk, 0x01 | rpIdHash32 | nonce32)   (P-256 scalar)
kh   = nonce32 | HMAC-SHA256(mk, 0x02 | rpIdHash32 | nonce32)
```

Only a 32-byte master key and a 4-byte global counter live in FDS (file
`0x1020`). The handle's MAC binds it to its `rpId`, so a handle cannot be
replayed on another origin. Crypto is self-contained SHA-256/HMAC plus
micro-ecc (uECC) for P-256.

**Keys live in internal flash, not a secure element.** This is a research
device: the master key is readable with physical access and a flash reader.
Do not use it as your only second factor for anything that matters.

---

## Transport details

### USB CTAPHID

- 64-byte HID reports on usage page `0xF1D0` (interface 2, endpoints EPIN3/EPOUT3)
- Commands: INIT (0x86), PING (0x81), CBOR (0x90), CANCEL (0x91), ERROR (0xBF), KEEPALIVE (0xBB)
- INIT with broadcast CID returns a 17-byte reply echoing the client's 8-byte nonce
- Fragmentation: messages > 60 bytes split across multiple CBOR packets

### BLE FIDO GATT

- Primary service UUID: `0xFFFD` (16-bit alias of the 128-bit base)
- Characteristics:
  - `FFF1` (Control Point) — write / write without response, 512 bytes
  - `FFF2` (Status) — notify, 512 bytes
  - `FFF3` (Control Point Length) — read, 2 bytes
  - `FFF4` (Service Revision) — read, 2 bytes
  - `0x2A28` (Service Changed) — indicate
- Uses a single vendor-specific UUID base for FFF1–FFF4
- The service is only registered when `STANDALONE_U2F=1` and the attribute table has room; if registration fails the firmware boots without BLE FIDO and logs the error

### NFC CTAP2

- ISO-14443-4 T=CL, INS `0x10` (`NFCCTAP_MSG`)
- Wraps a full CTAP2 command CBOR into an APDU
- Response is returned as ISO-7816 `61xx` / GET-RESPONSE chain
- CTAP1/U2F applet (AID `A0000006472F0001`, INS `0x01`/`0x02`) remains available as a fallback for readers that only speak U2F

---

## Attestation

CTAP2 uses **`none` attestation** → AAGUID is 16 zero bytes in authData and GetInfo, no attestation statement. No key/cert provisioning is needed for CTAP2.

CTAP1 (`REGISTER` / `AUTHENTICATE`) uses **packed attestation**. Provision a key/cert at runtime:

```sh
firmware/tools/gen_u2f_attestation.sh          # make a P-256 key + cert
hw u2f set-attestation -k att.key -c att.crt   # stored in FDS, survives reboot
```

Until a key/cert are provisioned, CTAP1 `REGISTER` output is not a usable credential.

---

## User presence & the buttons

**When the u2f mode is armed, pressing either button A or B (short press) grants
user presence automatically — no button binding required.** The LED changes color
to indicate the state:

| LED color | Meaning |
|-----------|---------|
| **Blue** (solid) | Armed, idle — waiting for button press |
| **Purple** (solid) | User presence granted (5 s window) — tap or send command now |
| **Yellow** (solid) | Processing (registering / authenticating) |
| **Green** (breathing wave, ~1 s) | Success — operation completed |
| **Red** (solid, ~1 s) | Error — CTAP2 operation failed |
| **Blue** (solid) | Done — back to idle |

The grant lasts 5 seconds and is consumed by one CTAP2 operation. A **long press**
on A or B disarms the mode (no binding required).

You can also bind `STANDALONE_ACTION` to a button for the traditional flow:

```sh
hw settings btnpress -b -s -f STANDALONE_ACTION
hw settings store
```

Then pressing that button grants UP the same way.

### Correct flow for NFC / iPhone

1. Device shows solid blue (armed)
2. Press **either button A or B** (short press) → green triple-flash
3. **Within 5 seconds**, tap the iPhone to the device
4. iPhone shows the WebAuthn prompt → complete the ceremony

### Correct flow for host CLI

1. Device shows solid blue (armed)
2. Press **either button A or B** (short press) → green triple-flash
3. **Within 5 seconds**, run the CTAP2 command:
   ```sh
   hw u2f ctap --cmd make-credential --rp-id example.com --client-data-hash <64 hex>
   ```

`authenticatorGetInfo` does not require user presence.

The host link (CLI `hw u2f ctap`, web terminal) is synchronous and cannot carry CTAP KEEPALIVE frames. If you trigger a request from the host without the prior physical press, the firmware rejects it with CTAP status `0x27` (operation denied). `standalone trigger` arms the mode but deliberately cannot grant user presence.

---

## Graceful degradation

If a transport fails to register (SoftDevice GATT table full, USB endpoint conflict, etc.), the firmware **logs the error and keeps running**. The mode arms only the transports that actually work. `authenticatorGetInfo` reports only the available transports in the `transports` array (key 9).

This means:
- A standalone build that cannot bring up BLE FIDO will still boot and offer USB CTAPHID + NFC
- A build without USB HID class will still offer BLE + NFC
- The user gets a working authenticator even if one transport is missing

---

## Tests

```sh
make -C firmware/application/src/standalone_modes/tests test
(cd software/script && uv run --project .. python -m unittest \
    tests.test_fido2_cbor tests.test_fido2_requests)
node software/Web/tests/test_multitap_web.js
```

The host test suite covers the core (GetInfo, options, algorithms, UP,
allow-list matching, CBOR, key derivation and signatures), CTAPHID INIT/CANCEL
and buffer separation, the BLE UUID/revision constants, and the Python/web CTAP
request encoders. It does not replace hardware interoperability testing.

---

## Not implemented, on purpose

- **U2F over CTAPHID (`CTAPHID_MSG` with CTAP1 commands).** CTAP1 stays on NFC
  only; the USB and BLE transports speak CTAP2.
- **BTDIS.** The BLE transport does the FIDO GATT service only.
- **PIN / UV.** No client PIN, no built-in UV, no `pinUvAuthParam`.

---

## Quick start checklist

1. **Build** with `STANDALONE_U2F=1` (and `STANDALONE_READ_REPLAY=1` if you want the read-replay mode too).
2. **Flash** the standalone artifact (UF2 or DFU) from a v2.14.1+ release.
3. **Bind** the ACTION button: `hw settings btnpress -b -s -f STANDALONE_ACTION && hw settings store`
4. **Arm**: `standalone set-mode u2f` then press TOGGLE (blue LED sweep → solid).
5. **Test GetInfo**: `hw u2f get-info` — you should see the transports array listing `usb`, `nfc`, `ble` (or a subset if a transport failed).
6. **Register a credential**: press **either button A or B** (green triple-flash), then within 5 seconds run `hw u2f ctap --cmd make-credential --rp-id example.com --client-data-hash <64 hex>`.
7. **Assert**: press **either button A or B** again (green triple-flash), then `hw u2f ctap --cmd get-assertion --rp-id example.com --client-data-hash <64 hex> --cred-id <handle from step 6>`.
8. **NFC / iPhone**: press **either button A or B** (green triple-flash), then within 5 seconds tap the iPhone to the top edge of the device.
9. **PC/SC**: present the device to an Android phone on webauthn.io (Chrome) or use a PC/SC reader with `python3 firmware/tools/u2f_nfc_test.py`.
