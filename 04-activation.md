# 04 — Activation (`0x25`)

Two independent gates stand between a peer and a working lock:

| gate | lives in | cleared by | visible on air? |
|---|---|---|---|
| `GATE_ENABLED` (Zigbee) | module RAM | reboot, factory reset | no |
| `SERIAL_ACTIVATED` (lock side) | module RAM | serial reset, reboot | only indirectly, via `0x3B` |

Answering the challenge opens the first. Nothing actuates until the second is also open. That is the
step every field report about this device missed, and it is the step the vendor app calls
"lock not authorized → set a 6-digit pin-code → wait for the authentication to complete".

## The request

`0xEACC` command `0x25`, **17 data bytes** (20-byte ZCL payload):

| offset | size | field | notes |
|---|---|---|---|
| 0 | 1 | `slot` | integration slot; the code becomes a PIN in this slot |
| 1 | 1 | `code_type` | always `0x00` from the vendor hub |
| 2 | 3 | code | 6 digits as packed BCD, first digit in the high nibble |
| 5 | 12 | padding | `0xff` × 12, unconditional |

Example, slot 1 and code `123456`:

```
01 00 12 34 56 ff ff ff ff ff ff ff ff ff ff ff ff
```

The filler is not decoration and not a length gate — there is no length gate in the module. It sits
where the module reads its fields, and the module drops six of the twelve.

### How the module maps it to the serial frame

The module rewrites the 17 bytes into a 27-byte serial frame:

| serial field | comes from |
|---|---|
| `slot` | `data[0]` |
| flag | `data[1]` |
| `code6` (6 bytes) | `data[2..7]` |
| `code3` (3 bytes) | `data[14..16]` |
| — | `data[8..13]` discarded |

So `code6 = [d1 d2 d3 ff ff ff]` and `code3 = [ff ff ff]` for a 6-digit code. Both "17" and "12" are
real numbers in different documents; 17 is the ZCL payload, and the module's field layout depends on
exactly where those bytes sit. Do not "clean up" the filler.

The serial frame is built in a specific order — inner CRC, scramble, bump the length field, outer CRC.
See [05-serial-link.md](05-serial-link.md). Getting the order wrong makes the lock wait for bytes that
never arrive.

## What happens next

```
peer                module                        lock
 0x25 (17 B)  ────▶  forwards 27 B (direct send, not queued)
                                                  validates the code
                                                  enters integration mode
                                                 ◀── activation ack (0x25 + ack class)
                     SERIAL_ACTIVATED = 1
                     requests product data (0x1B)
                                                 ◀── product data: fw / model / hw / api
                     0x3B session established ──▶ (only while the Zigbee gate is open)
 peer re-sends 0x25 ─▶ ...                        commits the code
```

Four things worth spelling out:

* **The code in the request becomes a real user PIN in that slot.** Verified with the console:
  `custom dm_get_user_code 1` afterwards returned slot 1, `userStatus 01`, and the six digits we sent.
  That is the vendor's "hub sets a 6-digit pin-code", and it needs no separate provisioning.
* **The request is a direct send, not a queued one.** It works even while `SERIAL_ACTIVATED` is 0,
  which is the whole point. Everything else (`0xFC`, `0xFD`, `0x0101` slot operations, lock/unlock) is
  queued and silently refused until activation.
* **`0x3B` is only emitted while the Zigbee gate is open.** So the ordering the vendor hub uses is
  gate first, activation second. A peer with a closed gate sees the activation succeed and never learns
  about it.
* **A second `0x25` follows the first.** The vendor hub's session handler re-sends the stored slot and
  code when `0x3B` arrives. The first request opens the lock's integration session; the second commits
  the code. Skipping it leaves a session with no committed code `[inferred]` — the ordering is verified,
  the commit semantics are not.
* **Once integrated, the lock ignores `0x25`.** Observed in the field: changing the code afterwards (and
  re-sending `0x25`) leaves the old code working and the new one refused. Changing a live integration
  code means redoing the lock reset with the new code set first. Re-sends on `0x3B` are therefore
  harmless but only do anything before integration takes.

## Session freshness

The lock does not accept `0x25` whenever it feels like it. It accepts it **while the serial session it
just opened is fresh**, and it opens that session only on a **power event** — a module reseat, or a lock
battery cycle. A soft reboot of the module leaves the serial link dormant and the request unanswered.

Measured sequence that works, every time:

```
reseat the module
wait for the console/log line "Received session established"
send 0x25 within the same second or two
```

Measured sequence that fails: reseat, then act a minute later. The frame goes out scrambled, the lock
answers nothing, four ack timeouts follow, and the module resets its RF interface (`0x2A`), which clears
`SERIAL_ACTIVATED` again.

Two install-side things that look like this failure but are not timing:

* **The module was not fitted while the lock was reset.** Resetting the lock with the module out leaves
the module and lock serial keys mismatched (see [10-user-guide.md](10-user-guide.md#why-the-lock-has-to-be-reset-before-a-module-is-fitted)):
the gate opens, `0x3B` arrives, `0x25` goes out and nothing acknowledges it — no serial-layer error
reaches the hub. The lock has to be reset again with the module fitted.
* **The module still holds another network's key.** Clear the module first (five battery cycles) so it
rejoins and pairs fresh, then reset the lock with the module fitted.

A subtlety that explains a lot of confusing logs: the module sometimes reboots **right after** the lock
reports session established. The useful window is the instant that line appears, not "the session".
Bursts fired from a script polling once a second arrive after the reset.

**Do not queue reads ahead of the `0xFE` answer on announce.** A read sent while the gate is still
closed (a state read on every device announce, say) occupies the per-device request queue until it times
out (~10 s, twice observed), and the challenge answer goes out behind it — past the fresh-session window.
Both PR implementations avoid this: the z2m converter bypasses the queue for its gate/activation sends
and skips the reconnect state read until the gate is known open; the ZHA quirk only reads after a frame
from the module has arrived, i.e. after the gate opened.

## The onboard reaction

An implementation should not depend on timing at all. It should:

1. answer every `0xFE` challenge, so the gate is open before the lock's session appears;
2. keep the integration slot and code;
3. re-send `0x25` on **every** `0x3B`.

Then a reseat self-activates with no manual step. Without a kept request, a reseat leaves the module
activated=0 and commands are accepted by the module and refused by the lock — which looks like a
protocol bug from the outside.

The code is **your door code**, not a platform constant, so there is no sane default. Where each
implementation keeps it:

| stack | source | survives an app restart? |
|---|---|---|
| ZHA quirk (the PR) | recorded from the `0x25` it sends through the cluster, in memory | **no** — re-send it once after every Home Assistant restart |
| z2m converter (the PR) | device options `integration_slot` / `integration_code` | yes, it is in `configuration.yaml` |

That difference is easy to trip over: in ZHA a reseat after a restart silently does nothing until you
send the request again, while z2m keeps re-activating on its own.

## What activation unlocks

| operation | before activation | after |
|---|---|---|
| `0xFC` read parameter | queued, silently dropped | answered with `0x19` |
| `0xFD` write parameter | queued, silently dropped | forwarded, lock acks with `0x18` |
| `0x0101` set / clear pin, tag | queued, silently dropped | forwarded, lock reports `0x31` / `0x32` |
| `0x0101` lock / unlock | answered with `status=1` failure | forwarded to the lock, bolt moves |
| `0x1B` product data | never sent | sent unprompted |
| `0x19` parameter responses | never sent | sent in answer |

The refusal is a single guard in the module's queue: `enqueue: Ignoring lock operations when not
activated`. Only serial command `0x10` and the direct-send paths (`0x25`, the `0x4E` answer) bypass it.

## The full state machine, as the vendor's own app sees it

| state | app shows | module | lock |
|---|---|---|---|
| uninterviewed | nothing | joined, gated, challenging | unchanged |
| interviewed | unsupported device | gated | unchanged |
| gate open | "lock not authorized" | enabled, activated 0 | unchanged |
| requested | "lock not authorized" | `0x25` forwarded | validating the code |
| lock activated | "Integration Session" sensor on | activated 1 | in integration mode |
| code committed | lock usable, no params/users yet | relaying | code committed `[inferred]` |
| integrated | params, users, alarms | activated + enabled | app-managed slots |

The vendor's own descriptor has a trap here: the profile that exposes `cmd.doorman.integration` is only
loaded after product data arrives, and product data only arrives after a successful integration. A
vendor hub whose variant flag did not persist shows a bare lock that **cannot be re-commissioned from
the app**. Our versions have no such trap, because the command is always available.

## Failure modes

| symptom | where it stops | cause |
|---|---|---|
| `0x25` sent, nothing at all | step "validating" | gate closed (the module dropped it before the serial link) |
| `0x25` sent, no ack, no product data, gate open | step "validating" | module/lock serial key mismatch: lock reset with the module out, or module from another lock |
| `0x25` sent, four ack timeouts, RF reset | step "validating" | lock session not fresh, or wrong code, or link already dead |
| activation ack arrives, `0x3B` never seen | announcement | Zigbee gate closed |
| activated 1, no product data | product data | lock rejected the code, or the request needs the second send |
| everything works, then stops after minutes | any | an unacked frame killed the serial link; a power event is the only recovery |
