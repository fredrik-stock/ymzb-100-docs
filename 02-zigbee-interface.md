# 02 — Zigbee interface

A normal Zigbee 3.0 joinable end device that behaves like nothing else on the market. Two things break
generic stacks: it does not declare its real manufacturer cluster, and it answers nothing until the
gate is open.

## Endpoint and clusters

One endpoint, `EP1`:

| item | value |
|---|---|
| profile | `0x0104` (HA) |
| device id | `0x000A` (door lock) |
| endpoint version | `0x00` |
| in (server) clusters | `0x0000` Basic, `0x0001` Power Configuration, `0x0003` Identify, `0x0004` Groups, `0x0005` Scenes, `0x0101` DoorLock |
| out (client) clusters | `0x0003` Identify, `0x0019` OTA Upgrade |
| **used but not declared** | **`0xEACC`** — the whole private interface |

`0xEACC` is not a ZCL attribute cluster. It has no attribute table and appears nowhere in the simple
descriptor. It carries commands only. The module transmits on it; a stock stack treats those frames as
an unknown cluster and drops them. A working integration must add the cluster locally.

`0xEACC` is Datek's code for the whole Doorman product line, not a Yale-specific one. The same cluster
turns up in the community's recovered definition for the Control4 `ZYA-C4-MOD-S` module, under two
different IDs (`0xEACC` in the version that merged into zigbee-herdsman, `0xFC04` in the 2026 PR that
tried to preserve it) — the module's own behaviour settles it: `0xEACC`.

## Addressing and frames

Direct APS unicast to EP1. **No binding.** The hub-side descriptor says `NoBinding: true` and every
command is a direct send. No group traffic.

The ZCL header is the usual three bytes: frame control, transaction sequence, command id.

| direction | frame control seen | notes |
|---|---|---|
| module → hub | `0x09` | cluster-specific, direction set, disable-default-response clear |
| hub → module, ordinary command | `0x11` | cluster-specific, direction clear, disable-default-response set |
| hub → module, gate ack | `0x19` | cluster-specific, direction **set**, disable-default-response set |

The direction bit is irrelevant to the module. It dispatches on the command id at payload offset 2 and
never reads the frame control byte. The frequently quoted `0x19` for a hub→device frame is "wrong" per
the spec and works anyway.

**But the manufacturer-specific bit is not irrelevant while gated.** The pre-message hook requires a
16-bit field at message-struct offset `0x0E` to be zero — the manufacturer-code slot `[inferred]` — and
the command id at payload offset 2 to be `0xFE`. A manufacturer-specific frame has a five-byte header,
so its command id sits at offset 4, and it is consumed. In practice: **the gate ack must be a plain
three-byte-header frame with no manufacturer code.** Once the gate is open, the dispatcher is reached
without that check and commands work with the manufacturer code set or clear.

## Exact lengths

The module tests the *whole ZCL payload* (`3 + data`) against a fixed value and rejects anything else —
both shorter and longer. The hub's parser is equally strict when it reads replies. Every row below is
exact.

| direction | command | data bytes | ZCL payload |
|---|---|---|---|
| hub → module | `0x01` legacy delete user | 1 | 4 |
| hub → module | `0x02` legacy change code | 3–12 | 6–15 |
| hub → module | `0x25` integration activation | 17 | 20 |
| hub → module | `0xFC` get parameter | 1 | 4 |
| hub → module | `0xFD` set parameter | 2 | 5 |
| hub → module | `0x4E` arm/disarm answer | 5 | 8 |
| hub → module | `0xFE` auth response | 32 | 35 |
| module → hub | `0x19` parameter response | 4 | — |
| module → hub | `0x1B` product data | 6 | — |
| module → hub | `0x25` integration report | 2 | — |
| module → hub | `0x30` alarm report | 4 | — |
| module → hub | `0x31` / `0x32` user added / removed | 3 | — |
| module → hub | `0x38` unknown tag | 10 | — |
| module → hub | `0x3B` session established | 0 | — |
| module → hub | `0x4E` arm/disarm request | 5 | — |
| module → hub | `0xFE` challenge | 16 | — |

The 17-vs-20-byte confusion around `0x25` is a measurement of two different things: 17 data bytes, 20
with the ZCL header. The community cluster definition's 12 bytes is simply wrong.

## Silence is the default

| situation | module behaviour |
|---|---|
| gated, any frame except a matching `0xFE` ack | consumed, **no** default response, no error |
| open, unknown command id | log line `Unhandled message: 0x%x`, consumed, no default response |
| open, wrong length | log line `Invalid length: 0x%x`, consumed, no default response |
| open, `0xFC00` ping | answers (see below) |

So "no answer" never means "success" and never means "unsupported" — it means consumed. A conforming
ZCL stack peer would return `UNSUP_CLUSTER_COMMAND` (`0x81`) or `INVALID_FIELD` (`0x85`); this module
does not, which is why a generic integration mis-reads it as a broken device.

## What the module answers on the standard clusters

Once the gate is open, ordinary ZCL reads work. These are the values from our unit.

| cluster.attr | meaning | value |
|---|---|---|
| Basic `0x0004` | manufacturer name | `ASSA ABLOY` |
| Basic `0x0005` | model identifier | `Yale YMZB-100` |
| Basic `0x0001` | application version | `31` |
| Basic `0x4000` | SW build id | `3.1` |
| Power `0x0020` | battery voltage, 100 mV units | `60` = 6.0 V |
| Power `0x0021` | battery percentage remaining | **no value answered** |
| Power `0x0031` / `0x0033` | battery size / quantity | `3` (AA) / `4` |
| DoorLock `0x0000` | lock state (1 locked, 2 unlocked) | live, authoritative |
| DoorLock `0x0003` | door state (0 open, 1 closed, 2 error) | live, authoritative |

Consequences:

* **There is no battery percentage.** `0x0021` is never answered. The only battery signals are status
  bit 7 (`lowbat`) inside a `0x30` report and the `0xA7` `replace_now` alarm type. Do not invent a
  percentage.
* **`sw_build_id` does not feed a firmware-update entity** in ZHA or z2m, because those read the OTA
  cluster's `current_file_version`, and this module is the OTA *client*, not a server.
* Both identity strings are compile-time literals in the firmware, so they name the product line, not
  the brand that sold the module.

### DoorLock attributes 0 and 3

The module maintains both from the lock's serial status and answers reads. They are the authoritative
lock and door state.

It also **accepts a reporting configuration** for both (min 0, max 900, change 1) and answers
`SUCCESS` — **and then never reports.** No `lock_state` attribute report has ever been seen from this
unit, across sessions with dozens of physical lock events. The module is a sleepy end device and does
not push. An integration must therefore read the attributes after every alarm that changes them, which
is what both published implementations do (ZHA also runs one read pass per session, right after the
module proves it is awake by transmitting).

### The `0xFC00` ping

A curiosity that is fully implemented: send a 5-byte command on cluster `0xFC00` with the third payload
byte zero, and the module answers with five bytes `[0x09][seq][0x00][b1][b2]`, echoing two bytes from
its own message structure. No vendor hub sends it. It exists, it works once the gate is open, and it is
the only thing on the standard side that answers with a custom shape.

## Sleepy end device behaviour

The module polls its parent roughly once a minute and sleeps between polls. Requests sent while it
sleeps are delivered on the next poll, or lost. Two practical rules:

* Expect loss and retry. Do not treat one timeout as evidence.
* Do not poll on a timer to "keep the link warm". See [11-tooling.md](11-tooling.md) for why that is
  actively harmful.

It re-parents to whatever router has the best LQI, including mains plugs. That is normal, not a fault,
and it means a router physically near the module hears everything the module broadcasts on `0xEACC`.

## Coordinator compatibility

Nothing here needs a specific coordinator. Verified with an EmberZNet-based ZBT-1 under both ZHA
(bellows) and zigbee2mqtt (`ember` adapter). Two notes for z2m users:

* `0xEACC` must be added as a device-local cluster by the converter; there is no global definition.
* A model-ID match cannot work on a freshly paired, gated unit (model ID is a Basic read). The
  converter's fingerprint is the node descriptor instead — manufacturer code, end device, one endpoint
  with the door-lock device id — which the stack reads before the gate matters.
