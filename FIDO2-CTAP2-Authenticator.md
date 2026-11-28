# FIDO2 / CTAP2 Authenticator (the `fido2` Standalone Mode)

**Available since v2.15.0.** The `fido2` standalone mode turns an **Ultra**
into a FIDO2/WebAuthn authenticator with three transports sharing one
transport-independent CTAP2 core:

| Transport | Protocol | Code |
|-----------|----------|------|
| **USB** | CTAPHID: generic HID class, 64-byte reports on usage page `0xF1D0`, interface 2 (EPIN3 / EPOUT3) | `firmware/application/src/fido2/fido2_usb_hid.c` |
| **NFC** | Internal NFCT, ISO-14443-4 T=CL; CTAP2 APDU `80 10 00 00`, CTAP1/U2F applet `A0000006472F0001` | `firmware/application/src/fido2/fido2_nfc.c` |
| **BLE** | FIDO GATT service `f1d0fffd-deaa-ecee-b42f-c9ba7ed623bb`, characteristics FFF1–FFF4 | `firmware/application/src/fido2/fido2_ble.c` |
| **Host debug** | `hw fido2 ...` (command IDs 7020–7025) over USB CDC / BLE NUS | `firmware/application/src/fido2/fido2_dbg.c` |

This is a full authenticator, not a second-factor-only stub: resident
credentials, packed self-attestation, and button-gated user presence and user
verification are all implemented. It is also a **research device, not a
security key** — see [Limits and honest caveats](#limits-and-honest-caveats).

---

## Build and availability

The mode is **opt-in at build time**: `STANDALONE_FIDO2=1`; all other
standalone flags stay at their default `0`. It is Ultra-only
(`PROJECT_CHAMELEON_ULTRA`).

```sh
cd firmware/application
make -j5 CURRENT_DEVICE_TYPE=ultra STANDALONE_FIDO2=1
```

For a persistent configuration, put the flag in `firmware/standalone_modes.mk`
(copied from `standalone_modes.mk.sample`); the Makefile picks it up
automatically. `CURRENT_DEVICE_TYPE=lite` does **not** include this mode.

Since v2.15.0, CI publishes a dedicated **`ultra-fido2-*`** artifact set
(DFU and UF2) in each release, because FIDO2's RAM budget cannot be shared
with the regular standalone-mode bundle. Flash that image if you want FIDO2
without building it yourself — see
[Building & Flashing § Prebuilt releases](Building-and-Flashing#prebuilt-releases).

| Property | Value |
|----------|-------|
| Mode name / ID | `fido2` / `0x11` (decimal 17) |
| Devices | Ultra only |
| Build flag | `STANDALONE_FIDO2=1` |
| Release artifact | `ultra-fido2-*` (since v2.15.0) |
| `requires_physical_user_presence` | `true` |
| Results / slot writes | none — credentials live in the FIDO2 FDS records |

---

## Arm the mode

```sh
standalone set-mode fido2         # no --opt-in needed: writes no tag or slot
standalone trigger                # arm from the host
# or: long-press the TOGGLE button
```

While armed, the mode answers on whichever transport the peer uses; the
5 ms tick pumps USB HID, BLE and NFC. `standalone status` and
`hw fido2 status` show live gate/transport state. Disarm with `standalone
disarm` or the TOGGLE button — disarming cancels a pending gate and hands the
NFC field back.

The web console's mode picker also lists `fido2` (value `17`).

---

## Buttons, user presence and user verification

Bind the button functions before using physical gestures:

```sh
hw settings btnpress -a -s -f STANDALONE_ACTION
hw settings btnpress -b -s -f STANDALONE_ACTION
hw settings store
```

Bind **both** buttons to `STANDALONE_ACTION` for short press. A short press of
either A or B grants **UP + UV together** in one gesture. Long press stays the
framework arm/disarm toggle (`STANDALONE_TOGGLE`) — unchanged. FIDO2 uses no
separate CLEAR function and no extended-press UV gesture.

| Gesture | Function | Effect in `fido2` mode |
|---------|----------|------------------------|
| Short press of either button (A or B) | `STANDALONE_ACTION` | grants **UP and UV** together |
| Long press of the TOGGLE button | `STANDALONE_TOGGLE` | framework arm/disarm — unchanged |

- Gate timeout: **30 seconds**. A grant is consumed by one CTAP operation.
- While a request waits for a gesture, USB/BLE emit CTAPHID **KEEPALIVE**
  (`0x3B`); NFC holds the ISO-DEP request.
- The UV gate emits `KEEPALIVE(PROCESSING)`, not `UP_NEEDED` — the host should
  not treat a UV wait as a presence prompt.
- `options.up=false` silent probes skip **only** the UP gate; UV is still
  enforced.
- Host debug grants (`hw fido2 grant up|uv`) bypass the physical touch; they
  exist for testing only.

> **Honest caveat:** a button is a local bench UV gate. It is **not** FIDO
> certified user verification — there is no PIN, no biometric and no identity
> binding. Treat `uv=true` here as "someone pressed a short button", not as
> proof of who they are.

---

## CTAP2 / CTAP1 surface

| Feature | State |
|---------|-------|
| Versions advertised | `U2F_V2`, `FIDO_2_0` only — no `FIDO_2_1` |
| `authenticatorGetInfo` (`0x04`) | Yes |
| `authenticatorMakeCredential` (`0x01`) | Yes — resident, packed self-attestation |
| `authenticatorGetAssertion` (`0x02`) | Yes — allow-list and discoverable credentials |
| `authenticatorGetNextAssertion` (`0x08`) | Yes |
| `authenticatorReset` (`0x07`) | Yes |
| `authenticatorSelection` (`0x0B`) | Yes |
| `authenticatorCancel` (`0x11`) | Yes |
| CTAP1 REGISTER / AUTHENTICATE / VERSION | Yes |
| Algorithms | ES256 (`-7`) only |
| CBOR | Canonical, definite-length |
| `clientPin`, `pinUvAuthProtocols`, credential management, `hmac-secret` | Not implemented / not advertised |
| `options` | `uv=true`, `up=true`, `rk=true`, `clientPin=false` |

GetInfo also reports the AAGUID, `maxMsgSize=1024`, `maxCredentialCount=16`,
`maxCredentialIdLength=64`, the sole ES256 algorithm entry, and transports
`["usb", "nfc", "ble"]`.

### AAGUID and authData

- AAGUID: `CHAMELEONFIDO2V1` — hex
  `4348414d454c454f4e4649444f325631`.
- authData: `rpIdHash[32] | flags[1] | signCount[4, big-endian]`, plus
  attestedCredentialData on registration.
- Flags: **UP** `0x01`, **UV** `0x04`, **AT** `0x40`.
- The signature counter increments on each assertion.

---

## Attestation

| Path | Format |
|------|--------|
| CTAP2 `makeCredential` | `fmt="packed"`, `attStmt={"alg":-7,"sig":DER}` — **self-attestation, no `x5c`** |
| CTAP1/U2F `REGISTER` | Embedded self-signed P-256 **batch** attestation certificate (554 bytes DER) and its matching batch key |

The U2F batch certificate subject is
`C=TW, O=Phreakbyte, OU=FIDO2, CN=ChameleonUltra U2F Batch Attestation`.
It and the batch key are compiled into the firmware; there is no runtime
provisioning command and no per-device certified key. A relying party cannot
use it to distinguish one ChameleonUltra from another.

---

## Credentials and storage

- Credentials are **resident by default** (`rk=true`); no stateless handle
  wrapping.
- Up to **16** records in FDS file `0x1011`, keys `0x0001`–`0x0010`.
- Each record holds a 64-byte credential ID, the P-256 private key, public key,
  `rpIdHash`, user ID, `credProtect` level 1, and the sign counter.
- `getNextAssertion` walks the resident set for discoverable (passkey)
  ceremonies.
- `hw fido2 reset` wipes all credentials.

> **Private keys are stored in device flash in clear text.** There is no
> secure element. Anyone with physical access and a flash reader can extract
> them. Do not use this as your only second factor for anything that matters.

---

## Transports in detail

### USB CTAPHID

- Generic HID class on interface 2, endpoints EPIN3 / EPOUT3, usage page
  `0xF1D0`, 64-byte reports.
- INIT capability advertises CBOR (`0x04`); multi-frame RX and TX are
  supported for messages larger than one report.
- KEEPALIVE `0x3B`: `0x01` PROCESSING, `0x02` UP_NEEDED.
- CANCEL aborts a pending request, which answers CTAP status `0x2D`
  (`CTAP2_ERR_KEEPALIVE_CANCEL`).

### NFC

- Internal NFCT, ISO-14443-4 T=CL; AID `A0000006472F0001`.
- SELECT returns `U2F_V2 9000`.
- CTAP2 APDU `80 10 00 00`; GETRESPONSE INS `0x11` with `61xx` chaining.
- Request chaining uses CLA `0x90`; CTAP1/U2F APDUs use INS `01` (REGISTER),
  `02` (AUTHENTICATE) and `03` (VERSION).
- While a gate is pending, the ISO-DEP request is held open until the button
  gesture or a host grant arrives.

### BLE GATT

- Primary service: `f1d0fffd-deaa-ecee-b42f-c9ba7ed623bb`.
- FFF1 control point: write, length `256` (`0x0100`).
- FFF2 status: notify, with CCCD.
- FFF3: control point length. FFF4: revision `0x20` = FIDO2.
- Framing: init `0x80|CMD | HLEN | LLEN` with a big-endian 16-bit length, then
  continuation frames `SEQ|data`. `MSG` (`0x83`) carries CTAP statuses;
  `ERROR` (`0xBF`) is used only for transport errors.
- The FIDO UUID is **intentionally absent from the scan response**: adding a
  third UUID overflowed the 31-byte scan response and caused an advertising
  boot-loop. The service is still GATT-discoverable.
- GATT registration failures are non-fatal; the firmware logs them and keeps
  the other transports running.

---

## Host debug commands

The CLI (and the web console terminal) talk to the same core without physical
touch. **The mode must be armed for these to work**, except `reset`, which
works while disarmed. `standalone trigger` arms the mode but cannot grant
UP/UV — use `hw fido2 grant` for that.

```sh
hw fido2 grant up                       # or: hw fido2 grant uv
hw fido2 ctap 04                        # CTAP2 getInfo (hex CBOR, transport=dbg)
hw fido2 ctap 01 a5 ... --uv -t 15      # inject makeCredential with uv_requested
hw fido2 ctap 02 a4 ... --transport nfc # assert which transport the request came on
hw fido2 creds                          # dump resident credential table
hw fido2 status                         # gates, counters, live state
hw fido2 u2f <hex>                      # raw CTAP1/U2F APDU incl. SW1|SW2
hw fido2 reset                          # wipe credentials (works while disarmed)
```

| Command ID | Name | Payload |
|-----------|------|---------|
| 7020 | `FIDO2_GRANT` | `u8` gate: 1=UP, 2=UV |
| 7021 | `FIDO2_CTAP` | `u8` transport, `u8` uv_requested, `u8[]` CTAP request → `u8` status + `u8[]` response |
| 7022 | `FIDO2_CREDS_LIST` | text dump of resident credentials |
| 7023 | `FIDO2_CREDS_RESET` | reset credentials; allowed while disarmed |
| 7024 | `FIDO2_STATUS` | text status |
| 7025 | `FIDO2_U2F_APDU` | raw APDU → raw response including SW |

`hw fido2 ctap` defaults to `--transport dbg` and a 10-second timeout;
`--transport` accepts `usb`, `nfc`, `ble`, `dbg`.

---

## Real WebAuthn usage and tests

Real browsers use WebAuthn over **USB HID** (CTAPHID); NFC and BLE are
available for readers and central devices that support them. Armed and with
the ACTION button bound, a normal registration/authentication ceremony simply
prompts for a touch; passkeys work because credentials are resident.

A real-host test with `python-fido2` 2.2.1 `Fido2Client` over `/dev/hidraw0`
passes registration, allow-list assertion and discoverable passkey assertion
with verified signatures.

```sh
# 11-step host smoke test (needs a connected device in fido2 mode)
cd software/script
uv run --project .. python ../../firmware/tools/fido2_smoke.py

# host unit tests: core, CTAPHID, BLE constants, mode integration
make -C firmware/application/src/standalone_modes/tests test
```

The unit suite covers 509 core checks plus 41 CTAPHID and 65 mode checks. It
does not replace hardware interoperability testing.

---

## Limits and honest caveats

- **Ultra only**, and an opt-in build (`STANDALONE_FIDO2=1`); CI ships it as a
  dedicated `ultra-fido2-*` variant since v2.15.0.
- BLE FIDO is **not advertised in the scan response** — discover it via GATT.
  There is no NFC-reader/BLE-central interoperability test in CI.
- RAM headroom is tight, about **3.3 KB** in the dedicated image.
- No `clientPin`, no `pinUvAuthProtocols`, no credential management, no
  `hmac-secret`; ES256 only; versions `U2F_V2` and `FIDO_2_0` only.
- Private keys live in flash in clear text — no secure element.
- The button-based UV gate is a bench convenience, not FIDO-certified user
  verification.
- The U2F batch attestation key is embedded and self-signed, not a unique
  certified per-device key.

---

## Quick start checklist

1. **Get the image**: flash an `ultra-fido2-*` UF2/DFU artifact from a v2.15.0+
   release, or build with `make -j5 CURRENT_DEVICE_TYPE=ultra STANDALONE_FIDO2=1`.
2. **Bind the buttons** (short press of either grants both UP and UV):
   `hw settings btnpress -a -s -f STANDALONE_ACTION`,
   `hw settings btnpress -b -s -f STANDALONE_ACTION`, `hw settings store`.
3. **Select and arm**: `standalone set-mode fido2`, then `standalone trigger`
   (or the TOGGLE button).
4. **Check GetInfo**: `hw fido2 ctap 04` — expect `versions` `U2F_V2` /
   `FIDO_2_0`, `rk/up/uv=true`, `clientPin=false`.
5. **Debug a registration**: `hw fido2 grant up`, `hw fido2 grant uv`, then
   inject a MakeCredential request with `hw fido2 ctap <hex>`; inspect with
   `hw fido2 creds`.
6. **Do a real ceremony**: open a WebAuthn site in a browser with USB HID
   access to the device and tap the ACTION button when prompted.
7. **Clean up**: `hw fido2 reset` wipes all FIDO2 credentials; `standalone
   disarm` hands the NFC field back.
