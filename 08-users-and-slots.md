# 08 — Users, slots and credentials

There is no user table. Everything is a **slot**, and the slot number alone decides what kind of
credential may live there. The lock enforces the ranges itself, in its own words:

```
Illegal user id, max 9
Illegal user id, should be 10-19
Illegal length, pin must be 4 or 6 bytes long
```

## The slot map

| range | holds | length | evidence |
|---|---|---|---|
| `0`–`9` | PIN | 4 or 6 digits | hub refuses add-PIN above 9; measured |
| `10`–`19` | tag (RFID) | 4 raw bytes | measured 10–15 accepted, 16 refused |
| `20` | temporary PIN, one at a time | 4 digits only | measured: 4 accepted, 6 refused |
| `0`–`19` | integration slot for `0x25` | — | hub rejects `slot >= 20` |

The app's tag range is `10`–`19`; on **this** unit slots 10–15 accepted a write and 16 came back
`error_code=0x28` (meaning unknown), so 17–19 are untested `[open]`.

## The record

`0x05` (PIN) and `0x16` (tag) carry the same shape:

| offset | size | field |
|---|---|---|
| 0 | 2 | `userID` (slot), u16 little-endian |
| 2 | 1 | `userStatus` — the vendor hub hardcodes `1` |
| 3 | 1 | `userType` — hardcoded `0` |
| 4 | 1 | length of the code **in packed bytes**, not digits |
| 5 | n | the code |

PIN digits become nibble pairs, first digit in the high nibble: `"1234"` → `12 34` (length 2),
`"123456"` → `12 34 56` (length 3). A tag id is raw bytes; the digit-equals-byte rule does not apply.

Nothing else is in the record. No name, no timestamp, no code type, no schedule. The vendor's app
carries a name and a creation date, and the hub keeps them; the lock never sees them and never reports
them back.

A live write, verified end to end:

```
set_pin_code slot 2, code 987654   →  02 00 01 00 03 98 76 54
answer: set_pin_code_response(Success)
report: 0xEACC 0x31  15 00 02      (status 0x15, error 0, slot 2)
```

Entered at the keypad from outside, that code opened the door.

## No read-back. None.

| verb | result |
|---|---|
| `0x06` get PIN code | `UNSUP_CLUSTER_COMMAND` (`0x81`) |
| `0x17` get RFID code | `UNSUP_CLUSTER_COMMAND` |
| `0x0A` get user status | not answered at all (35 s) |

The module implements the **write** verbs of `0x0101` only. A slot's content can be reconstructed from
the writes you made plus `0x31`/`0x32`, and nothing else. That shadow table can silently drift from the
lock, which is why any surface built on this must present actions, not state.

The console has `custom dm_get_user_code <slot>`, which does read back (slot, status, code) — but that
needs physical access. The keypad is otherwise the only way to confirm a code works.

## What works, what does not

| operation | verb | result |
|---|---|---|
| add or update a PIN | `0x05` | works, 4 or 6 digits, any slot 0–9 |
| add or update a tag | `0x16` | works, slots 10–15 measured |
| clear one PIN | `0x07` | works, reports `0x32` |
| clear one tag | `0x18` | not exercised here; the vendor hub has no sender for it |
| clear everything | `0x08` then `0x19` | works, and there is no confirmation — it takes every live credential with it |
| disable without deleting | `0x09` | answered `SUCCESS`; whether the lock honours `Disabled` for an existing code is **untested** |
| read back a code | any | **no** |
| temporary 1-day code | `0x05` slot 20 | record is accepted, code is **refused at the keypad** |

### Clearing: two paths

The vendor hub branches on Basic attribute 1: below `40` it clears a slot with the legacy `0xEACC` `0x01`
carrying one byte, `userID & 0xff`; at or above `40` with DoorLock `0x07`. Our unit reports `31`, so the
legacy path is the vendor's choice — but `0x07` was also observed working on it, reporting `0x32
user_removed`. Both paths are real. The legacy one truncates slots above 255.

## Tag enrolment

The workflow that works, with no phone and no vendor app:

1. Present an unenrolled tag at the lock's reader.
2. The lock emits `0xEACC` `0x38` carrying the id it read at payload bytes 3–6.
3. Write that id to a free tag slot with `0x16`.
4. Tap again. The lock reports `0x30` type `0x21` (`tag_unlock`) with the slot in the level byte, and
   the door opens.

Details worth knowing:

* A phone's NFC reading of the same tag was one nibble off, and the record written from the phone was
  rejected. The lock is the reader; use its id.
* The `0x38` payload has a leading `0xff` before the id and three `0xff` after. Only bytes 3–6 are the
  enrolment value.
* The frame is ack'd at the serial layer, so it needs no hub answer. It also does not interact with the
  arm/disarm request.
* The vendor hub logs it as an unhandled command, which is why enrolling a second tag on a stock
  FutureHome install means reading the hub log.

## Temporary codes

The vendor models a temporary access as slot `20` with a **4-digit** PIN, one at a time, `valid for 24
hours` per the lock's manual (menu item 5). Measured:

* `0x05` slot 20 with `4321` → `Success` + `0x31 user_added(error 0, slot 20)`.
* A 6-digit write to slot 20 → `GeneralFailure`. A regular slot accepts 4 *and* 6.
* The stored code is then **refused at the keypad**.

So a hub can create the record but not a working temporary code. The panel's own registration writes
lock-side state — presumably the 24 h expiry — that the `0x05` record cannot express. The vendor's own
hub cannot reach the slot anyway: its add-PIN path rejects `slot >= 10`, and `0x16` has no caller.

Still `[open]`: whether the 24 h runs from the write or from first use, and whether a 4-digit code in a
*regular* slot is short-lived too.

## Tag + PIN on one access: not possible here

The vendor app has a `tag+pin` code type that sends both credentials for one `slot_number`. On this
hardware it cannot work: a PIN may only exist at slots ≤ 9 and a tag only at 10–19, so one slot cannot
legally hold both. The vendor's own adapter rejects the code type outright, and no artifact shows a
two-slot pairing or any two-factor flag.

The lock's **own** menu 4 does offer an optional 4-digit PIN with a tag, as a panel-local feature. In
Integrated Mode the panel does not program codes at all, so that path is unreachable from a hub.

## What a hub-side surface can and cannot represent

| vendor concept | expressible over the wire | why |
|---|---|---|
| slot ↔ credential | yes | `0x05` / `0x16` keyed by slot |
| credential type | yes, by slot range | PIN ≤ 9, tag 10–19 |
| user name | **no** | never sent to the lock |
| creation date | **no** | app/hub only |
| enable / disable | yes via `0x09`, but the lock's honouring is untested | nothing else sends a status ≠ 1 |
| temporary code | **no working mechanism** | slot 20 + 4 digits, refused at the keypad |
| tag + PIN | **no** | one slot cannot hold both |
| read a code back | **no** | get verbs unimplemented |
| delete | yes, per slot | `0x07` / `0x18`, or legacy `0x01` |

Practical consequence for a ZHA or z2m integration: it is a set of **actions** plus a passive report
stream. Codes are typed in a service call or a script, never into an entity field, and the lock's
`0x31`/`0x32` plus the `0x30` level byte are the only feedback.

## Safety notes for anyone testing on a live door

* Know which slots hold live credentials before writing anything. On our unit slot 1 is the house PIN
  and slot 14 is a working tag; both are excluded from every automated surface for that reason.
* `0x08` + `0x19` wipe the whole table with no confirmation and no undo. Treat it as destructive.
* A tag write can be accepted by the module and refused by the lock. Check the `0x31` error byte, not
  the ZCL response.
* Disabling a credential you cannot read back is a one-way door until someone tries the keypad.
