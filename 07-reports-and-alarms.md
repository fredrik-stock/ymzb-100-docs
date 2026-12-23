# 07 — Reports, alarms, and the arm/disarm handshake

The lock authors the content of every report. The module relays bytes and interprets nothing. That makes
the reports trustworthy and the enumerations opaque: two numeric tables the lock's own log cites are in
a manual we do not have.

## `0x30` — the alarm report

Four bytes, relayed verbatim from a 10-byte serial frame:

| byte | field | state |
|---|---|---|
| 0 | status bits | verified. **Snapshot at event time, not the live state** |
| 1 | error code | position verified, meaning unknown ("tab 7, p 41") |
| 2 | alarm type | partly verified through the vendor hub's table ("tab 8, p 45") |
| 3 | alarm level / detail | partly verified; for credential events it is the **user slot** |

The module's own log strings cite the tables:

```
err code (tab 7, p 41): 0x%x
alarm type: 0x%x, level: 0x%x (tab 8, p 45)
```

Neither table is in the module firmware or in the vendor hub software. They are in the lock's
service/integration manual.

### The steady heartbeat

Our unit emits these about every 66 s, in pairs, ~50 ms apart:

| bytes | status | error | type | level | hub name |
|---|---|---|---|---|---|
| `00 29 b4 01` | 0 | `0x29` | `0xB4` | 1 | unknown |
| `00 29 b1 01` | 0 | `0x29` | `0xB1` | 1 | `door_comm_error` |

`00 29 b3 01` appears once after a module reboot. These are **link status, not lock activity**: the
status byte is a zero snapshot, and the error code never changes while the lock is idle. Both are
candidates for the "module paired but nothing works" reports: the module↔lock link is reporting an
error every heartbeat cycle.

An integration should publish these raw but must not let them drive an `action` field. Ours classify
`0xB1`/`0xB3`/`0xB4` as link status: raw fields update, `action` does not.

### Alarm type table (the vendor hub's names)

This is what FutureHome's hub calls each type. Values it does not map are logged as
`unknown_alarm_evt` — they are not invalid, just unnamed by that build.

| type | level | name |
|---|---|---|
| `0x09` | 0 | `jammed` |
| `0x12` | — | `keypad_lock` |
| `0x13` | slot | `keypad_unlock` |
| `0x15` | — | `manual_lock` (thumbturn) |
| `0x16` | slot | `manual_unlock` |
| `0x18` | — | `rf_lock` |
| `0x19` | — | `rf_unlock` |
| `0x1B` | — | `auto_relock_complete` |
| `0x20` | slot | `tag_lock` |
| `0x21` | slot | `tag_unlock` |
| `0x23` | 0 / 1 | `door_opened` / `door_closed`; other levels `door_invalid` |
| `0x24` | — | `long_pressed` |
| `0x25` | — | `user_blocked` |
| `0x26` | — | `user_enabled` |
| `0x27` | — | `bad_float_id` |
| `0x28` | — | `failed_to_lock` |
| `0x29` | — | `lever_pressed` |
| `0x2A` | — | `hook_bolt_change` |
| `0x2B` | 1 / 2 | `alarm_mode_home` / `alarm_mode_away` |
| `0xA1` | 1..7 | `tamper_invalid_code`, `tamper_cover_removed`, `tamper_force_open`, `3min_lock_cleared`, `alert_cleared`, `alert_home`, `alert_away` |
| `0xA7` | — | `replace_now` (batteries) |
| `0xB1` | — | `door_comm_error` |

Everything else, including `0xB3` and `0xB4`, is unmapped.

**The level byte is the user slot for credential events.** Measured: the tag in slot 14 reports
`0x21` level 14; codes in slots 1 and 2 report `0x13` with level 1 and 2. Door events keep their own
level meaning, so the field is per-type. Remote events carry `0xff` there.

That makes per-slot usage attributable from `0x30` alone, with no slot report needed. Useful, and one of
the few nice surprises in this protocol.

### Error codes

Byte 1 of every report, including `0x19` parameter answers and `0x31`/`0x32` slot reports. `0x29`
throughout our idle logs. No artifact names them; the vendor hub maps none of them. Publish raw.

**Do not confuse the two enumerations.** The hub's alarm table is keyed on the `0x30` **type** byte
only. The `0x31` byte 1 is the lock's error code from a *different* table, and the two collide on the
number `0x28`. A write to tag slot 16 answered `0x31` with `error_code=0x28`; that is *not*
`failed_to_lock`, and the earlier guess that the tag range ends at 15 rested on that misreading. The
reason for the refusal is unknown `[open]`.

## `0x31` / `0x32` — slot added / removed

Three bytes: `status_bits, error_code, slot`. Sent by the lock when a slot record changes.

The ZCL response to the write is the **module's** dispatch status; the `0x31`/`0x32` `error_code` byte is
the **lock's** answer. Both can disagree, and did: `set_rfid_code_response(Success)` arrived together
with `0x31` `error_code=0x28`. Only the second one means the lock refused.

Observed: clearing a slot that had held a 4-digit PIN reported `error_code=0x22`, while two slots that
had held 6-digit PINs reported `0`. Same verb, same `SUCCESS` response. The trailing byte separates
them; what `0x22` means is `[open]`.

## `0x38` — unknown tag at the reader

A tag that is not in the lock's table makes it emit this, carrying the id the reader saw:

```
15 00 ff 17 44 30 4f ff ff ff
```

| offset | byte | meaning |
|---|---|---|
| 0 | `15` | status bits |
| 1 | `00` | error code |
| 2 | `ff` | constant in the only sample; role `[open]` |
| 3–6 | `17 44 30 4f` | **the enrolment value** |
| 7–9 | `ff ff ff` | padding |

The four bytes at offset 3 are exactly what `0x16` accepts. **This is the enrolment channel.** Present a
tag, read its id from `0x38`, write it to a free tag slot, done. A phone's NFC reading of the same tag
was `17 44 33 4f` — one nibble off — and the slot written from the phone reading was rejected. The lock
is the reader; trust it, use the phone only as a cross-check.

The vendor hub cannot use this: its dispatcher has no `0x38` arm, so a FutureHome install logs the frame
as unhandled. Our implementations declare it and publish the id: the ZHA quirk as the `unknown_tag`
diagnostic sensor, the z2m converter as the `unknown_tag` property.

## `0x4E` — the arm/disarm handshake

The only lock report that gets **no** serial-layer ack. The Zigbee answer *is* the ack.

### Device → hub, the request

Five payload bytes, relayed from a 12-byte serial frame:

| idx | field | example (code, slot 1) |
|---|---|---|
| 0 | status bits | `15` |
| 1 | error code | `00` |
| 2 | credential slot | `01` |
| 3 | unnamed, always 0 in every sample | `00` |
| 4 | **the lock's serial sequence number** | `2e` |

The module reads the lock's 6-byte data block as a `u32` plus `frame[2]`, so `frame[8]` and `frame[9]`
are **dropped**. If the lock distinguishes arm from disarm in one of those, no hub can see it `[open]`.

### Hub → module, the answer

Five bytes. Only two are read:

| idx | meaning | must be |
|---|---|---|
| 0–2 | ignored (loaded only for the log line) | anything |
| 3 | `cor_seq_no` | **the request's `payload[4]`** — the lock's serial seq |
| 4 | `operating_parameter` | one opaque decision byte |

The module then sends an 11-byte serial reply carrying that seq and that one byte. Get `payload[3]` wrong
and the lock cannot correlate, so it drops the answer silently. There is no range check on the decision
byte, no state written, and nothing goes back to the hub.

The answer bypasses the outbound queue entirely, so it works even while `SERIAL_ACTIVATED == 0`.

### The stall

| observation | value |
|---|---|
| code unlock, slot 1, unanswered | 8.68–8.94 s |
| same, answered with `operating_parameter` 0 | 8.881 s |
| same, answered with `operating_parameter` 1 | 8.897 s |

Answering changes nothing measurable. The module's whole timer inventory is 500 ms, 1000 ms, 3000 ms and
~60 s, none of which is near 8.9 s, so the delay is lock-side.

**The actual cause is parameter `0x12`.** With `0x12 = 1` the lock runs its part-alarm exchange on every
unlocking credential; with `0x12 = 0` it sends no `0x4E` at all and opens immediately, verified with two
different credentials. So the request is real and answerable, but the lever is upstream. See
[06-commands.md](06-commands.md).

Independent corroboration: another hub vendor on this same module (Homely) shipped a changelog entry
saying the "disarming failed" message was fixed so the lock opens immediately once the correct code is
entered, delivered automatically, with nothing done on the lock.

## Remote commands echo nothing

A `lock_door`/`unlock_door` initiated by the hub produces **no** `0x30` report. The lock does not echo
hub-initiated operations. Only physical manipulation generates events, which is why the DoorLock
attributes must be read back after a remote operation as well.

## What an integration should wire

| signal | source | notes |
|---|---|---|
| lock state | DoorLock attr `0x0000`, read after every state-changing alarm | never from the `0x30` status byte |
| door state | DoorLock attr `0x0003`, same | `2` collapses forced-open and jammed |
| last action | `0x30` type, mapped through the table | keep `unknown` for `0xB1`/`0xB3`/`0xB4` |
| last user slot | `0x30` level for `0x13`/`0x16`/`0x20`/`0x21`; or `0x31` | `0xff` means remote |
| raw alarm fields | `0x30` bytes 0–3 | publish raw, they are the only ground truth |
| slot changes | `0x31` / `0x32`, with the lock's error byte | the write response is not the verdict |
| tag to enrol | `0x38` bytes 3–6 | the only enrolment source |
| low battery | status bit 7, and `0xA7` `replace_now` | there is no percentage |
| link health | the `0xB1`/`0xB3`/`0xB4` heartbeat frequency | useful diagnostic, not state |

One warning for anyone mirroring this into a UI: the heartbeat pair is frequent and looks like an
alarm. It is the module↔lock link talking, not a door event. Treat it as link status or every idle
minute will produce a bogus action.

## Enumerating the missing tables

`[open]`. Nothing on the air names an unmapped type, so there are two routes:

* **Ask for the manual.** The tables are cited as "tab 7, p 41" and "tab 8, p 45". The public consumer
  guide has no numbered tables, so it is a service/integration document. Ask a Yale/Datek dealer,
  Verisure, or the EVA/Onics support channel.
* **Build the matrix empirically.** Every physical event produces a `0x30`. Record type and level for
  each of: keypad lock, keypad unlock, tag lock, tag unlock, RF lock/unlock, thumbturn, door open/close,
  three wrong codes, forced open, cover tamper, bolt jammed, auto-relock, 3-minute lock clearing, alarm
  mode home/away, battery removal. That cannot name an unknown type, but it pins a number to a real
  event, which is what `0xB3`/`0xB4` need.

A companion ambiguity to keep in mind while decoding: a 4-byte `0xEACC` payload is valid as both a `0x30`
and a `0x19`. Only the frame's command id settles which handler ran.
