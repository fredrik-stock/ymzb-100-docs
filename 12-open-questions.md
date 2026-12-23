# 12 — Open questions

Everything still unknown, ordered by what it would unblock, with the cheapest test for each.

## The gate

| # | question | why it matters | test |
|---|---|---|---|
| G1 | what selects which `K32` a unit carries? Two units with the same manufacturer code `0x101D` use different keys (`49.0.101.80` → EVA, `48.0.101.80` → `TABLE32`) | decides whether one rule or both keys is the only option — the implementations answer every known key meanwhile | a third unit's version and console key, or an EVA hub's `AuthResponse` |
| G2 | who first programs token `0x27`? | a fresh module may need a lock ceremony before any hub can talk to it | serial capture from a virgin module, or an SWD watchpoint on the token |
| G3 | does the lock push a different key on a fresh commissioning, or always the same constant? | same as G2, from the lock side | serial capture across a lock reset |
| G4 | would a 12-byte or otherwise malformed `0x25` be accepted? | the community definition documents 12 bytes; ours requires 17 | send 16- and 12-byte payloads to an open module and watch the log |

## Activation and the serial link

| # | question | why it matters | test |
|---|---|---|---|
| A1 | what does the *second* `0x25` actually do — commit, re-validate, or nothing? | our re-send-on-`0x3B` works, but for the wrong reason we might regress | send `0x25` once, never again, and see whether the lock stays usable |
| A2 | does the lock ack a `0x25` carrying a *wrong* code? | decides whether a user ever sees the session sensor light up on a bad code | one wrong-code integration with a serial capture |
| A3 | what triggers `SER_MSG_CHANGE_ENABLE_KEY` (`0xFE`) from the lock? | the only in-band `K32` writer; unexplained | serial capture across reseat, first integration, lock reset |
| A4 | what are the 14 bytes of the module's `0x44` reply? | key material or a capability list | serial capture |
| A5 | what are `frame[8]` and `frame[9]` of the `0x4E` request? the module drops them | if one names arm vs disarm, no hub can distinguish the two | serial capture during one unlock |
| A6 | what is the serial serial-link CRC algorithm, exactly? | needed to build frames from scratch with confidence | compare `custom crc` output with a captured frame's trailing two bytes |
| A7 | is the PRNG behind the challenge and `DOORMAN_KEY` seeded per boot or constant? | whether two units can generate related keys | `custom random_key` twice, compare |
| A8 | what increments `REBOOT_CTR` (token `0x28`)? no writer in the app image | explains the five-battery-cycle path mechanically | bootloader image, or an SWD watchpoint across five cycles |
| A9 | which serial opcode does `DL_LOCK`/`DL_UNLOCK` become? | a module emulator or a serial-only integration needs it | serial capture during a remote lock |
| A10 | does a cold command after days of idle go through, or does the link need a warm-up frame first? | decides whether the idle death is universal or a rig artefact | leave a unit idle for a day, then send one command |
| A11 | the lock ignores `0x25` once integrated: does anything short of a lock reset clear that state? | decides whether changing the integration code always needs the full reset ritual | send `0x25` with a new code after integration, then after a module reseat, then after a lock reset |

## Reports and tables

| # | question | why it matters | test |
|---|---|---|---|
| R1 | the numeric meaning of the error-code table ("tab 7", manual p 41) | every report carries an error code; we publish it raw | obtain the installer/service manual |
| R2 | the numeric meaning of unmapped alarm types and levels ("tab 8", p 45) | `0xB3`/`0xB4` are our unit's steady state and unnamed | same manual, or the empirical matrix in [07-reports-and-alarms.md](07-reports-and-alarms.md) |
| R3 | what is the domain of the `0x4E` answer's `operating_parameter` byte? | the only decision channel, and 0/1 change nothing | one unlock per candidate value with a serial capture |
| R4 | what is the leading `0xff` in the `0x38` payload? | a second tag enroller must reproduce the record exactly | capture `0x38` for two different tags and compare |
| R5 | what are the three DoorLock attributes the module writes from `0x19` parameter answers (`0x21`, `0x23`, `0x24`)? | a peer might be able to read parameters back through them | read those attributes after known parameter writes |
| R6 | can `0x11` (alarm mode) ever answer? | the vendor exposes it; ours refuses read and write | retry with `0x12` at both values, and with an alarm partner configured |

## Slots and credentials

| # | question | why it matters | test |
|---|---|---|---|
| S1 | do tag slots 17–19 exist? slot 16 refused with `error_code=0x28` | the app claims 10–19 | write 17, 18, 19 and check the `0x31` error byte |
| S2 | what does `userType` mean, and what do `userStatus` values other than `1` do? | could be the enable/disable and the temporary-code mechanism | write a record with status 3 and try the code |
| S3 | is a `Disabled` credential actually refused by the lock? | `0x09` answers `SUCCESS` but nothing proves the lock honours it | disable a live test code, try it at the keypad |
| S4 | does the 24 h temporary-code expiry count from the write or from first use? | decides whether slot 20 is usable at all | create the record via the panel, then wait |
| S5 | why does a 4-digit code clear with `error_code=0x22` while a 6-digit one clears with 0? | the error byte is our only slot feedback | more clears with both lengths |

## OTA and identity

| # | question | why it matters | test |
|---|---|---|---|
| O1 | which `(manufacturerCode, imageType)` will the client accept in a response? | the client asks with `0x101D`; the only image available declares `0x1337` | one post-gate `imageNotify` per code |
| O2 | is a `49.x`-or-later EVA/Datek image obtainable? | the only route to a firmware update on this unit | EVA cloud, or the vendor |
| O3 | was Homely's "unlock immediately" fix the `0x12` parameter or something else on their hub? | corroborates or contradicts our fix | a Homely hub capture, or their changelog detail |

## Gaps in the published implementations

Not protocol unknowns — things the two PRs simply do not do yet. Each is a small contribution.

| gap | both | ZHA | z2m |
|---|---|---|---|
| the `0x30` level byte (which slot was used) is not exposed | yes | no slot field at all | no — `action` only |
| a freshly paired, gated unit cannot attach | — | quirk matches on manufacturer/model, which are behind the gate | solved: the fingerprint is the node descriptor |
| the integration request does not survive a restart | — | in-memory, lost on HA restart | on disk in the device options |
| a Datek-coded (`0x1337`) module is not picked up | yes | signature filter admits only `0x101D` | pre-gate fingerprint requires the ASSA ABLOY code |
| surface the upstream z2m rewrite dropped | — | still has `arm_hold_time`, `user_code_blocking`, `unknown_tag`, product data | dropped `arm_hold_time`, `user_code_blocking`, product data (`0x1B`), `clear_all`, the 30-odd diagnostics, and most alarm labels |

`0x38` publication is no longer a gap: the ZHA quirk exposes `unknown_tag`, z2m publishes `unknown_tag`
in its follow-up commit.

## Negative results worth not re-testing

| claim | status |
|---|---|
| a hub-specific APS/link key binds the module | false. Default TC link key, empty link-key table |
| the brand is encoded on the module | false. No partner string, no brand token, no brand in the OTA identity |
| an OTA can re-key the module | false. The image never reaches the token area |
| the `0x30` status byte is the live lock state | false. It is the alarm frame's snapshot and can be zero |
| `0xEACC` is `0xFC04` | false. The module uses `0xEACC`; `0xFC04` is the community definition's ID |
| get PIN / get RFID work | false. `UNSUP_CLUSTER_COMMAND` |
| a battery percentage exists | false. `0x0021` is never answered |
| a tag write that returns `Success` was accepted by the lock | false. Check the `0x31` error byte |
| a denied `0x25` can be retried until it takes | false. Only a fresh session works |
| the gate key follows the node-descriptor manufacturer code (`0x101D` → EVA) | false. Two `0x101D` units in the field use different keys (firmware `49.0.101.80` vs `48.0.101.80`); answer with every known key |
| a wrong-key digest is penalised, delayed or counted | false. Firmware path logs `ERROR: non matching sha`, consumes the frame, keeps the challenge; no counter or timer is touched |
| `0x25` changes a code that is already integrated | false. Once integrated the lock ignores it |
