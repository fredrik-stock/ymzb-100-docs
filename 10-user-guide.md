# 10 — What the user-facing steps actually do

Every non-obvious step in the vendor procedures, and the protocol reason behind it. Read this before
[13-end-user-guide.md](13-end-user-guide.md), which is the procedure itself.

Short version: the module is not a lock accessory that plugs in and works. It has to be **claimed by
the lock** first, and the claim needs a fresh power-on session plus a code. Every odd ritual in the
vendor documentation exists to create or preserve that state.

## Who owns what

| party | owns |
|---|---|
| lock mainboard | codes, tags, master PIN, the slot table, the motor, the alarm/error codes, the serial key store |
| module | the Zigbee radio, the serial bridge, the gate key, the lock↔Zigbee translation |
| hub / coordinator | the integration code, the user records it sends, the parameter values |

The module has no idea what a valid code is. The lock decides, and reports. That is why a command can
be "accepted" and do nothing.

## The five battery cycles

**What people say:** "remove and reinsert the top battery five times to put the module in pairing mode."

**What it does:** it makes the module **forget its network and join fresh**.

The module keeps a boot counter in NV token `0x28`. At boot it reads the counter, and if it is 5 or
more it arms a one-shot "factory reset" latch. The next Zigbee stack event then leaves the network, and
the module is unjoined and ready to join a new one. A single reseat keeps the network and performs a
*secured rejoin*; five quick cycles trips the reset branch.

Every boot also clears the counter to 0, so it only accumulates when the cycles are fast enough to
complete inside the boot delay windows. That is why the procedure is mechanical rather than "reboot it
five times over a minute".

**A single blink is the documented success indication**, not a failure. The English EVA article's
"flashes rapidly" wording is the thing that misleads people; the module blinks *once* when it enters
pairing mode.

Observed on our unit, with a console attached:

| action | join type |
|---|---|
| module reseat | `STANDARD_SECURITY_SECURED_REJOIN`, network retained |
| top battery × 5 | leaves the network, then `STANDARD_SECURITY_UNSECURED_JOIN` |

`[inferred]` on the exact mechanism: the reset branch and the counter are read directly from the
firmware, but nothing *in the application image* increments token `0x28`. The incrementer is either in
the bootloader or in a retained latch. The behaviour is verified; the counter's writer is not.

Side effect worth knowing: a `POGO4` external reset is **not** the same thing and does not trip this
branch. It reboots the module and closes the Zigbee gate, nothing more.

## Why the lock has to be reset before a module is fitted

Two independent reasons, either of which ruins the install.

**1. The serial key deadlock.** The lock and module share a 16-byte serial key. On a first pairing the
lock asks with key id `0` and the module generates the key. On a *later* pairing the lock asks with key
id `1` or higher and expects the module to already have the key — which a module from another lock does
not. The module then builds the wrong key, the lock never acks, the module times out and resets the link,
and it loops. Its own log says it:

```
KeyID > 0 and a doorman_key is not previously generated
```

Nothing recovers this from the Zigbee side, from a rejoin, or from re-powering. The **lock** has to
forget the key id, which is what its reset procedure does. So: a used lock plus a used module is a known
bad combination unless the lock is reset with the module fitted. Field-confirmed the hard way: a lock
reset done with the module *out* produced exactly this loop — gate open, `0x3B` arriving, `0x25` sent,
nothing acknowledged, no error anywhere on the Zigbee side. Redoing the reset with the module fitted
fixed it.

**2. Mode and slot ownership.** Fitting a partner module switches the lock into **Integrated Mode**,
where the app/integration owns code management. Previously entered codes and tags may be invalidated.
A lock that was managed by someone else's hub is still in that mode with that hub's slots.

The vendor reset procedure (batteries out, inner cover off, flip the Easy/Advanced switch, reassemble,
set a master PIN with the `P` button) exists to put the lock back into a known state. Note the vendor's
own note: **the switch position is irrelevant** — the lock enters Integrated Mode by itself when a
module is present. The switch is part of the reset ritual, not a mode selector.

**Why the door must be open** during that reset: it is the vendor's requirement for the lock reset
procedure, so the bolt is not driven against a closed frame. It applies to the *lock* reset, not to
module pairing or inclusion. We wasted time treating it as a precondition for everything.

## The master PIN prompt

FutureHome's procedure says: *"when the lock asks you to input a master-pin — ignore it, and continue
without setting a pin on the lock."* EVA's guide says the lock must have one. The two vendors disagree
and the behaviour is the same.

What matters for us: **a master PIN is not needed for the Zigbee path.** In Integrated Mode the panel
does not program codes at all; codes come from the hub side. The master PIN is a lock-local admin
credential for the panel's menu, and the integration does not use it.

Field note on the prompt itself: one installer answered it with six arbitrary keypad digits and the
integration announced itself; another attempt ended with the lock sitting in the prompt, unresponsive.
Recovery was: module out, lock reset again, enter the master PIN on the keypad, then refit and repeat.
So entering a real six-digit master PIN is the safest way through the prompt.

## "Lock not authorized", and the six-digit code

**What the vendor app shows:** the freshly paired module appears, reports state, and refuses every
command. The app says "lock not authorized" and asks for a six-digit pin-code. After that an
"authentication" completes and the device works.

**What it is on the wire:** `0xEACC` command `0x25`. One request, 17 bytes:

```
slot, 0x00, six digits as packed BCD, 0xff × 12
```

The module forwards it to the lock. If the lock's serial session is fresh, the lock acks, accepts the
module, and **stores the code as a real user PIN in that slot**. That is the vendor's "set a pin-code for
your lock" — the code is a door code, not a hub credential.

Nothing authenticates the hub here. Hub authentication happened earlier, invisibly, when the gate
opened. This is why nobody at a vendor ever documented a gate: from their side it is a constant in their
firmware that always works.

### Why it sometimes does not take

The lock only acks while the session it opened on its last power-on is **fresh**. In practice:

| when you send `0x25` | result |
|---|---|
| seconds after a module reseat, once the session is up | acked, activation sticks |
| a minute or more after | unacked, four timeouts, RF reset, activation lost |
| after a module soft reboot | unacked — the lock does not re-initiate the link |
| after a module reseat *if* your software re-sends on `0x3B` | acked automatically |
| any time, when the lock was reset with the module out | unacked and silent — the module and lock serial keys do not match |
| after integration already succeeded | ignored — the lock keeps the code it stored |

That last row is the fix. An integration that caches the slot and code and re-sends the request on every
session-established event makes a reseat self-activating. Both implementations here do.

### Where the code lands

The slot in the payload is the slot the code becomes. The vendor hub allows `0`–`19` and in practice
uses slot 1 or 0. Whatever you put there is a real credential that opens the door, so treat the
integration slot as a live credential slot from the moment you send it.

## The disarm warning and the 8.9-second wait

**What people see:** enter a code, the lock pauses about nine seconds, says *"disarming failed, alarm
might still be active"*, then opens.

**Why:** the lock is running its own part-alarm exchange. On an unlocking credential it sends a
disarm request to the module and waits for an answer representing "there is an alarm system, here is its
state". On a standalone V2N there is no alarm system, so nothing sensible can answer, the lock times out,
says so, and only then opens.

**The lever is configuration parameter `0x12`:**

| `0x12` | behaviour |
|---|---|
| `1` | the exchange runs: ~8.9 s plus the voice line |
| `0` | no exchange at all: immediate, silent unlock |

Measured with two different credentials. Writing `0` is the fix, and it is a supported write, not a hack.

Two traps in the vendor material:

* The vendor descriptor's comment on `0x12` reads "disable DoormanPartAlarmSystem as it is not a part of
  a bigger system", i.e. it tells you to write **`1`** — the value that causes the delay. Our own notes
  had it backwards for a while. Go by the measured effect.
* Answering the disarm request (which is possible and correct) does **not** shorten the wait. Tried with
  two different answer values, 8.88 s either way. One hub vendor fixed this exact symptom from the hub
  side, so the answer byte is a lever whose value we have not found — but it is not the lever that
  matters here.

  Neither published implementation answers it: the request arrives as a declared-but-unhandled command
  and falls through to a log line. Since `0x12 = 0` removes the request entirely, that changes nothing
  a user can observe.

Related parameter: `0x11` (**alarm mode**) cannot be read or written on a V2N. Both answer with a refusal
plus reason `15 26`. The vendor hub exposes it anyway; its entity stays empty here. `0x13` (user code
blocking) mirrors the panel's menu 8 and is readable.

## Why codes and tags come from the hub, not the keypad

In Integrated Mode, key management moves to the integration. The panel's programming menus stop working.
The lock's own reader still reads tags, and the keypad still reads codes; it just will not let you
*register* new ones locally.

The lock still does all validation. A hub-paid code and a keypad-entered code go through the same slot
table.

## Tags: the lock is the reader

There is no way to read a tag's bits from the module or from the hub. To enrol a tag you must present it
to the lock, which then announces the id it read on `0xEACC` `0x38`. That id is the enrolment value.

A phone reading the same tag is a cross-check at best; ours was one nibble off and the slot written from
it was rejected. Use the lock's own report.

## Why nothing can be read back

`getPinCode`, `getRfidCode` and `getUserStatus` are not implemented by this module. The lock's slot table
is write-only from the Zigbee side. So:

* a UI cannot honestly say "slot 3 is set";
* the only confirmation a write took is the lock's `0x31`/`0x32` report;
* the only way to prove a code works is the keypad.

The console has a read-back (`custom dm_get_user_code`), which needs physical access.

## Why the 1-day code does not work from a hub

The temporary code lives in slot 20 with four digits. The lock accepts the record and stores it — and
then refuses the code at the keypad. The panel's own registration also writes the expiry state that
`0x05` cannot express. So a hub can create the record but not a working temporary code.

## Why the lock state sometimes lags in Home Assistant

The module maintains DoorLock attributes 0 (lock state) and 3 (door state) from the lock's serial
status, and answers reads — but it **never reports them**. It accepts a reporting configuration and then
ignores it. A generic integration that waits for attribute reports will show a stale lock forever.

Every integration that works does the same thing: read both attributes after each alarm that changes
them. Our quirk does that, with a debounce and one retry.

Also: a remote lock/unlock produces no alarm report at all, because the lock does not echo hub-initiated
operations. Physical events report; remote ones do not.

## Why the module looks dead after a while

Any frame sent to the lock after the serial link has idled (observed: about two minutes) goes unacked.
Four timeouts and the module resets the RF interface, which clears the activation. After that, nothing
works until the next **power event** — a module reseat.

This is not a keepalive problem to be solved by polling. A blind poll has the same failure: any frame
that lands while the lock is busy with a door operation is fatal. The vendor hub reacts to lock events
rather than polling on a timer, and our implementations do the same.

If you have been debugging this with a UART attached to the module: **the UART may be the cause**. A
mains-powered, earthed UART sharing ground with a battery-powered floating lock, or a bench supply
paralleling the lock-side rail, kills the link within minutes. Ours stayed up past five hours with
nothing attached.

## Summary: what each ritual is for

| step | what it actually does |
|---|---|
| lock reset (batteries, cover, switch, `P`) | makes the lock forget the previous pairing key and its old Integrated-Mode slots |
| module reseat | one power event; rejoin with the network retained; opens a fresh serial session for activation |
| top battery × 5 | factory reset of the module: leaves the network, joins fresh |
| single blink | success, pairing mode entered |
| "lock not authorized" + 6 digits | `0x25`: the lock accepts the module and the code becomes a real PIN |
| "wait for authentication" | the lock's ack, the module reporting the session, and the request being re-sent to commit the code |
| part-alarm / "disable DoormanPartAlarmSystem" | parameter `0x12`; write `0` for a fast, silent unlock |
| master PIN prompt | ignore it for the Zigbee path; it is a panel-local credential |
| door must be open | vendor requirement for the lock reset, so the bolt is not driven against the frame |
