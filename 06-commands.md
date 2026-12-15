# 06 — Command and payload reference

Payloads only. For why a command exists, see the thematic documents. All lengths are data bytes unless
stated. "ZCL payload" means header + data.

## `0xEACC` — the private cluster

No attribute table. Configuration lives in the `0xFC`/`0xFD` commands, not in attributes; the vendor hub
*represents* them as attributes in its own descriptor, which is hub bookkeeping, not the wire.

### Hub → module

| id | name | data | layout |
|---|---|---|---|
| `0x01` | legacy DATEK delete user | 1 | `userID & 0xff` |
| `0x02` | legacy DATEK change code | 3–12 | `[open]` inside the range; needs a 4- or 6-digit code |
| `0x25` | integration activation | 17 | `slot, 0x00, code[3 BCD], 0xff × 12` |
| `0x4E` | arm/disarm answer | 5 | `[0..2]` ignored, `[3]` = echo of the request's serial seq, `[4]` = operating parameter |
| `0xFC` | get parameter | 1 | `parameter_id` |
| `0xFD` | set parameter | 2 | `parameter_id, value` |
| `0xFE` | auth response | 32 | `SHA256(challenge16 ‖ BE16(module_nwk) ‖ K32)` |

`0x04` and `0x38` are **not** implemented inbound by the module. `0x38` exists only as a report.

### Module → hub

| id | name | data | layout |
|---|---|---|---|
| `0x19` | parameter response | 4 | `status_bits, error_code, parameter_id, value` |
| `0x1B` | product data | 6 | `status_bits, error_code, fw, product_code, hw, api` |
| `0x25` | integration report | 2 | two bytes; first discarded, second stored by the hub. Emitter not recovered `[open]` |
| `0x30` | alarm report | 4 | `status_bits, error_code, alarm_type, alarm_level` |
| `0x31` | user added | 3 | `status_bits, error_code, slot` |
| `0x32` | user removed | 3 | `status_bits, error_code, slot` |
| `0x38` | unknown tag | 10 | `status_bits, error_code, 0xff, tag_id[4], 0xff × 3` |
| `0x3B` | session established | 0 | no fields at all |
| `0x4E` | arm/disarm request | 5 | `status_bits, error_code, credential_slot, 0x00, serial_seq` |
| `0xFE` | challenge | 16 | fresh PRNG bytes |

`0x25` and `0xFE` exist in **both** directions with different payloads. Match on direction, and for
`0x25` on the length (17 vs 2).

The `status_bits, error_code` pair is the shared prefix of every report except `0x3B` and the `0x25`
report. See [07-reports-and-alarms.md](07-reports-and-alarms.md).

### Product data (`0x1B`)

| byte | field | encoding |
|---|---|---|
| 2 | `fw` | packed BCD: `0x21` = `2.1` |
| 3 | `product_code` | `0x02` = `V2x`, `0x03` = `V2x Finland`, `0x58` = `L3`, else `Unknown(0xnn)` |
| 4 | `hw` | packed BCD, `0x01` = `0.1` |
| 5 | `api` | packed BCD, `0x20` = `2.0` |

Our unit: fw `2.1`, model `V2x`, hw `0.1`, api `2.0`. The module also writes Basic `0x0003` and
`0x4000` from this frame.

## The configuration parameters

Seven ids, and only these seven are polled by the vendor hub. One request per id; no batching.

| id | name | domain | measured behaviour |
|---|---|---|---|
| `0x01` | `silent_mode` | `1` quiet, `2` low, `3` high | write takes effect on the lock, audible |
| `0x02` | `auto_relock` | `0x00` off, `0xFF` on — **not** 0/1 | write takes effect |
| `0x05` | `language` | `1` EN, `4` DA, `5` NO, `6` SV | write takes effect, lock speaks the new language |
| `0x10` | `arm_hold_time` | `10`–`200`, 100 ms units | write takes effect; HA shows `30` = 3 s |
| `0x11` | `alarm_mode` | `0` off, `1` home, `2` away | **unavailable on a V2N.** Read *and* write return nack + `15 26` |
| `0x12` | `part_alarm_enabled` | `0` / `1` | decides whether an unlock runs the part-alarm handshake. See below |
| `0x13` | `user_code_blocking` | `0` / `1` | mirror of the panel's menu 8. Readable; not exercised |

`0x10` deserves a note: the vendor's FIMP API documents 1000–20000 ms, the wire carries one byte in
100 ms units, and the live value `0x1E` = 30 = 3 s.

**No write is acknowledged.** `0xFD` is unacked at the ZCL layer; confirmation is an `0x19` on a later
read. And a refused write is retried three times, then treated as a timeout, so a rejection never
reaches the host. Read back or don't believe it.

### `0x12` — the one parameter that changes how the lock feels

| value | what the lock does on an unlocking credential |
|---|---|
| `1` | sends `0x4E` (arm/disarm request), waits ~8.9 s for an answer nobody sends, announces *"disarm failed, alarm might still be active"*, then opens |
| `0` | sends no `0x4E`, opens immediately and silently |

Measured with two different credentials. The vendor descriptor's comment on this parameter reads
"disable DoormanPartAlarmSystem as it is not a part of a bigger system", i.e. it tells you to write
**`1`** — the value that *causes* the delay. Do not trust the comment; the effect is what is measured.

Answering the `0x4E` request with either `operating_parameter` 0 or 1 changes nothing measurable. The
lever is upstream: this parameter. See [07-reports-and-alarms.md](07-reports-and-alarms.md).

### Refused writes, and why they look like a hang

```
success: 18 B1 0B 02 00 00        set 0x01 = 1
refused: 18 B2 11 02 15 26        set 0x11 = 1
```

Class `B1` = ack, `B2` = nack, and the two bytes after it are the lock's reason (`15 26` on both read
and write of `0x11`, so it is "not applicable here", not an error). The module treats the nack as a
non-ack: the queue entry retires through its retry counter instead, and the reason never reaches the
host. Worse, a refused `0xFC` *read* produces an 8-byte nack frame where the module expects 10, so it is
dropped as a bad length and no `0x19` ever arrives. Three scrambled nacks in a row trigger the RF reset,
which clears `SERIAL_ACTIVATED`.

Practical rule: never write an unvalidated parameter id, and expect `0x11` to fail.

## Status bits

Byte 0 of every report. Names come from the module's own log printer.

| bit | mask | name |
|---|---|---|
| 0 | `0x01` | locked |
| 1 | `0x02` | broken |
| 2 | `0x04` | bolt out |
| 3 | `0x08` | secure on |
| 4 | `0x10` | closed |
| 5 | `0x20` | autolock |
| 6 | `0x40` | 3-minute lock |
| 7 | `0x80` | low battery |

**This byte is the alarm frame's snapshot, not the live lock state.** It has read `0x00` while DoorLock
attributes said locked and closed. Never derive lock state from it.

## `0x0101` — DoorLock

Standard cluster, non-standard semantics underneath.

| id | name | data | layout |
|---|---|---|---|
| `0x00` / `0x01` | lock / unlock | 0 | empty payload, **no PIN** |
| `0x05` | set PIN | n | `userID u16 LE, userStatus, userType, len(code), code` |
| `0x16` | set RFID | n | same record, raw tag bytes instead of packed digits |
| `0x07` | clear PIN | 2 | `userID u16 LE` |
| `0x18` | clear RFID | 2 | `userID u16 LE` |
| `0x08` / `0x19` | clear all PIN / RFID | 0 | empty |
| `0x09` | set user status | 3 | `userID u16 LE, userStatus` — answered `SUCCESS` |

Not implemented by this module, verified live: `0x06` get PIN and `0x17` get RFID answer
`UNSUP_CLUSTER_COMMAND` (`0x81`), and `0x0A` get user status is not answered at all.

The `len` field counts **packed bytes**, not digits. PIN digits are nibble pairs, first digit high:
`"1234"` → `12 34`, length 2; `"123456"` → `12 34 56`, length 3. A tag id is raw bytes, so digits do
not equal bytes.

Slot rules measured on this lock:

| range | holds | accepted lengths |
|---|---|---|
| `0`–`9` | PIN | 4 or 6 digits |
| `10`–`19` | tag | 4 raw bytes |
| `20` | temporary PIN | 4 digits only; 6 is refused |

See [08-users-and-slots.md](08-users-and-slots.md) for what actually works and what does not.

### Attributes

| attr | name | direction | notes |
|---|---|---|---|
| `0x0000` | lock_state | module → hub | `1` locked, `2` unlocked. Authoritative |
| `0x0003` | door_state | module → hub | `0` open, `1` closed, `2` error. Authoritative |
| `0x0023` | auto relock time | hub → module | vendor writes it as a ZCL Write Attribute, seconds |
| `0x0024` | sound volume | hub → module | same |

The two attribute ids sit one above the ZCL R6/R7 numbering (`0x0022`, `0x0023`), so a strict ZCL peer
misreads them.

The module also writes three DoorLock attributes from each `0x19` parameter answer (reported as `0x21`,
`0x23`, `0x24`). What they mean is not re-derived `[open]`; do not treat them as a parameter cache.

## `0x0000` / `0x0001` — Basic and Power

Standard reads, answered only while the gate is open.

| attr | meaning | notes |
|---|---|---|
| Basic `0x0001` | application version | `31` on our unit; the FutureHome image's table says `21` |
| Basic `0x0004` / `0x0005` | manufacturer name / model id | `ASSA ABLOY` / `Yale YMZB-100` |
| Basic `0x0003` / `0x4000` | hardware version / SW build id | written from product data |
| Power `0x0020` | battery voltage, 100 mV | `60` = 6.0 V |
| Power `0x0021` | battery percentage | never answered |
| Power `0x0031` / `0x0033` | size / quantity | AA / 4 |

## `0x0019` — OTA

Client only. `0x01` query next image, `0x03` image block request, `0x06` upgrade end request. See
[09-ota.md](09-ota.md).

## `0xFC00` — ping

Send a 5-byte command with payload byte 2 = `0`; the module answers
`[0x09][seq][0x00][b1][b2]`, echoing two bytes of its own message structure. No vendor hub uses it.
