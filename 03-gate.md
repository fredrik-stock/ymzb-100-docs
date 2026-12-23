# 03 — The gate (`K32`)

The single most important thing about this device. While the gate is closed the module **consumes every
inbound ZCL frame and answers nothing**. No Basic read, no DoorLock, no OTA. It looks like a dead or
broken device. It is not.

The gate is not a Zigbee security feature. It sits above the stack, in the module's own application, in
`emberAfPreMessageReceivedCallback`. It exists to bind the module to the vendor that sold it.

## What the module does while gated

| frame | behaviour |
|---|---|
| anything except `0xEACC` | consumed, dropped |
| `0xEACC` with a command id other than `0xFE` | consumed, dropped |
| `0xEACC` `0xFE` with the right 32-byte digest | gate opens, the same frame is then dispatched normally |
| `0xEACC` `0xFE` with a wrong digest | consumed, log line `ERROR: non matching sha` plus a hexdump of the 32 bytes received, challenge kept. No counter, no delay, no state change |

ZDO is **not** gated. Node descriptor and simple descriptor answer normally, which is why a coordinator
can join and interview the device far enough to see `0x101D`, EP1 and the cluster list, and then gets
nothing else.

The gate is a *pre-message* hook, so it filters **inbound** traffic only. A gated module still
transmits: its 16-byte challenge, its `0x30` alarm reports, its `0x31`/`0x32` slot reports. It
suppresses only `0x3B` session-established, whose emitter tests the gate flag. **Gated means deaf, not
mute.** Reading "the module is silent" from the air is a misdiagnosis; the correct reading is

```
only 0xFE challenges + 0x30 reports on air, forever  =  normal gated behaviour
```

## The challenge and the answer

```
module (gated)                                   peer
  PRNG 16 bytes ── 0xEACC/0xFE challenge ───────▶
                                                  digest = SHA256( challenge[16]
                                                                  ‖ BE16(module_nwk)
                                                                  ‖ K32[32] )
  ◀──────────────── 0xEACC/0xFE 32 bytes ────────
  compare 32 bytes at payload offset 0
   equal  ⇒ gate open, this frame is dispatched
   differ ⇒ consumed, challenge stays
```

Three details that decide whether it works:

1. **`module_nwk` is the module's short address, not yours.** Take it from the challenge frame's source
   address (`senderShortId`), big-endian. A peer that hashes its own address fails on every retry. This
   is an interop trap, not a device defect.
2. **The challenge is fresh every time.** A digest computed for an older challenge, or for an older
   short address, fails. If the module has rejoined to a new address, recompute.
3. **The answer is exactly 32 bytes of digest**, 35-byte ZCL payload with the header. No length prefix,
   no envelope, no encryption.

A verified pair, for checking an implementation (challenge, nwk, digest):

```
challenge  25 4a 94 4a f6 ec d3 ad 5a d6 c5 e3 cd f3 8f 1e
nwk        0x1E48
K32 EVA    D7A5…
digest     6ded3eff93c99e0f30ee8acb3582a135c8390e60b59405879bc9a10fc40268f6
```

The same challenge and address, but with FutureHome's `TABLE32`, gives a different digest that this
module rejects.

## When the module sends a challenge

| trigger | when |
|---|---|
| stack status network-up (`0x90`) | on join, on rejoin, on reseat |
| Zigbee key establishment success (`0x65`) | on the key-exchange path |
| retry timer, ~60 s (`0xEA61` ticks `[inferred]`) | while the gate is closed |

So a peer must answer **every** challenge, not just the first. Any reboot closes the gate and starts
the loop again.

## `K32` — what it is and where it lives

`K32` is 32 bytes in the module's NV token `0x27`, index `0x7F`. It survives reboot, a factory reset,
and an OTA (the image cannot reach the token area). It is read in exactly one place: the digest.

| platform | value |
|---|---|
| EVA (our module) | `D7A532FA1DA83B937B9FDD1C899EA763DE2407704DE9DD447024FA9EA73FE484` |
| FutureHome (`TABLE32`) | `101112131404050607081a1b1c1d15161718191e1f00010203090a0b0c0d0e0f` |

FutureHome's value is a permutation of `0x00`–`0x1F`, a build-time constant in the vendor hub software
that nothing writes. EVA's was read from our module's console, stable across resets and power cycles.
The two
differ, which is the whole "EVA module only works with an EVA hub" story: it is a key lockout, not a
firmware or region lockout.

**Which value a unit carries is not a property of the vendor line, and not of any field readable over
the air.** Two units in the field, both reporting the same node-descriptor manufacturer code `0x101D`:

| firmware (OTA `fileVersion`) | node-descriptor manufacturer code | key that opens it |
|---|---|---|
| `49.0.101.80` (our unit) | `0x101D` | EVA value |
| `48.0.101.80` (a field report) | `0x101D` | `TABLE32` |

The wrong key has a clear symptom: the gate stays closed and challenges keep arriving about every 60 s
forever. With the right key there is one challenge per power event and then silence.

Open: what actually selects the value (firmware build, region, provisioning), and whether a given
build is consistent about it. Two units cannot settle that `[open]`. Both known values are platform
constants, not per-unit secrets, and the implementations below answer with every known key rather than
betting on a correlation.

### Who can write `K32`

| path | details | verified? |
|---|---|---|
| lock → module, serial `change enable key` (`0xFE`) | 40-byte frame, key at offset 6, length-checked only | yes, writer exists in firmware |
| module console `custom set_enable_key <64 hex>` | writes token `0x27` | yes |
| SWD / flash programmer | token `0x27` index `0x7F` | `[inferred]` |
| anything over Zigbee | — | **no writer exists** |

That last row is the important one. **A wrong `K32` cannot be fixed over the air, by anyone.** The only
Zigbee command that could make the lock re-key the module is `0x25`, and `0x25` is behind the gate.
The chicken and egg is deliberate.

### Which key your implementation uses

Neither published implementation guesses the key from the device any more; both answer **every** known
key with one digest per key, which is safe because a mismatching digest has no side effect (see the
table above: consumed, logged, challenge kept).

| stack | how |
|---|---|
| ZHA quirk (the PR) | answers every challenge with a digest for EVA's value and one for `TABLE32`. No setting, no file. |
| z2m converter (the PR) | answers with every known key when the `enable_key` option is unset; set the option to `eva`, `futurehome` or 64 hex characters to pin it to one |

One wrinkle in the ZHA quirk worth knowing: its signature filter only admits a unit whose
manufacturer code is `0x101D` or absent, so a Datek-coded (`0x1337`) module is excluded even though its
key is in the table. Widen the filter if that is your unit.

## The lab shortcut

The console has `custom set_enabled 1`, which writes the gate flag directly with no key involved. It is
per boot, exactly as limited as a correct ack, and it needs physical access. Use it for bench work;
never as a product feature.

## Why this matters beyond "reads fail"

* **OTA is gated too.** An `imageNotify` is consumed like any other non-`0xEACC` frame, so no firmware
  update can even be offered, let alone accepted, while the gate is closed. See [09-ota.md](09-ota.md).
* **The vendor's own commissioning is behind it.** The whole "lock not authorized" ceremony runs over
  the open gate. See [04-activation.md](04-activation.md).
* **The interview is behind it.** The model ID that hubs match descriptors on is a Basic read, so a
  vendor hub must answer the challenge before it can even select the right device profile.
* **A gated module cannot be distinguished from a broken one** by standard tooling. If a coordinator
  shows the node descriptor but every read times out, this is the first hypothesis, not the last.

## Implementing the ack

Minimal shape, language-neutral:

```
on inbound ZCL frame:
    if cluster != 0xEACC: ignore
    if cmd != 0xFE or len(payload) != 16: ignore
    nwk   = frame.sender_nwk                      # the module's, big-endian
    ch    = payload[0..16]
    dig   = sha256(ch + be16(nwk) + k32)
    send  cluster=0xEACC, cmd=0xFE, payload=dig   # 3-byte ZCL header, no mfg code
```

Two implementation notes from ours:

* The ack is sent as frame control `0x19` (cluster-specific, direction server→client). That is the
  byte pattern that opened the gate on hardware; the module only cares that the manufacturer-code field
  is zero and the command id is at payload offset 2.
* Never log `K32`, the digest, or the digest input. `K32` is a platform constant, not a per-unit
  secret, but logs travel.
* Answering with every known key costs one extra frame per challenge, and the module logs one
  `ERROR: non matching sha` line plus a digest hexdump for the key that did not match. Nothing else.
