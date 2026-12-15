# 05 — The module↔lock serial link

The module and the lock mainboard talk over a two-wire UART hidden inside the lock. Nothing about this
link is public, and we do not have the lock's firmware — everything below comes from the module's own
receive/transmit code, the frame builders, and live console captures.

Direction matters everywhere. The same command id appears in both directions; the class byte is what
separates them.

## Frame layout

| offset | size | meaning |
|---|---|---|
| 0 | 1 | command id |
| 1 | 1 | class: direction, kind, scramble bit |
| 2 | 1 | sequence, 7-bit, incremented per frame, wraps |
| 3 | 1 | `len` = **total length − 6** |
| 4 | 2 | spare, zero in every builder, inside the scrambled region |
| 6 | len−2 | payload |
| last 2 | 2 | CRC-16, big-endian, over bytes `[0 .. total−3]` |

The receiver buffers until `buf[3] + 6` bytes exist, and rejects both shorter and longer frames. A
frame is therefore not self-describing beyond `len`; get that byte wrong and the lock waits forever.

## Class byte

| value | meaning |
|---|---|
| `0xA0` | command, module → lock |
| `0xA1` | reply, module → lock |
| `0xA2` | error reply, module → lock |
| `0xA8` | command, module → lock, **scrambled** |
| `0xB0` | command/report, lock → module |
| `0xB1` | ack, lock → module |
| `0xB2` | nack, lock → module |
| `0xB8` / `0xB9` / `0xBA` | the same three, scrambled |

Bit 3 is the scramble flag, so the scrambled classes are the plain ones with `| 8`. The link is
bidirectional on one byte: `0xA0`–`0xA2` are outbound and `0xB0`–`0xB2` inbound. The class plus the
command id identifies a message; neither alone does.

## CRC

Two bytes, big-endian, over everything before them. The routine is at `0x264F6`. Its polynomial was
never read out by hand; the module's own console oracle (`custom crc`) is **CRC-16/CCITT-FALSE** — poly
`0x1021`, init `0xFFFF`, no reflection, xorout `0` — and every capture is consistent with the same
function `[inferred]`. Verify against any captured frame before trusting it in your own code.

Three bad CRCs in a row reset the RF interface.

## Scramble

A stream cipher, not a MAC. The module builds a 16-byte nonce block, encrypts it with AES-128-ECB under
a working key, and XORs the frame with the result on a 16-byte period:

```
L→M block = LIC[4] ‖ MIC[4] ‖ BE32(LC) ‖ BB BB BB BB
M→L block = MIC[4] ‖ LIC[4] ‖ BE32(MC) ‖ AA AA AA AA
```

Applied to `buf+4 .. buf+4+len−1`, so it covers the two spare bytes and the payload. Both directions use
the same routine, which is why the module's log calls it "(de)Scramble".

Authentication is the CRC plus the MIC/LIC binding, not the cipher. The scramble exists to make the
link non-obvious, not to provide confidentiality against someone with the key.

## Three keys, never mixed

| key | storage | used for |
|---|---|---|
| `DOORMAN_KEY` | NV token `0x26`, 16 bytes | seeds the serial working key |
| derived working key | RAM | AES-128 for the scramble, the MIC/LIC frames, the encrypted-key exchange |
| `K32` | NV token `0x27`, 32 bytes | the Zigbee gate only |

`DOORMAN_KEY` is generated **by the module**, from its own PRNG, and only when the lock asks with key id
0. Nothing from the lock is mixed in. On a first pairing the module fills its RAM working-key buffer
with `FF` × 16, hands the lock a key wrapped under that computable value, and writes the token only
after the lock acks the encryption info. That is why an empty token still produces a well-formed reply.

`K32` never enters this link except as data inside one frame (`change enable key`). A re-pairing lock
cannot change `K32`, and a lock writing `K32` cannot change `DOORMAN_KEY`.

## Session handshake

| # | message | id | what happens |
|---|---|---|---|
| 1 | lock → module, device information | `0x44` | carries the lock's **key id**. `0` ⇒ generate a fresh `DOORMAN_KEY`, set `KEY_NEWLY_GENERATED`. Non-zero ⇒ load token `0x26`. Derive the working key, reply with a 14-byte `0x44` |
| 2 | lock → module, pairing request | `0x36` | if a key was just generated, send `0x21` encryption info; else go straight to MIC/LIC |
| 3 | lock → module, encryption info ack | `0x21` + ack | commit token `0x26`, re-derive the working key, then send MIC |
| 4 | lock → module, MIC/LIC | `0x3A` | 24 bytes: MIC 4 bytes at offset 6, LIC u32 at offset 10. Module verifies an AES-CMAC over the frame. Mismatch ⇒ retry after 3 s |
| 5 | lock → module, session established | `0x3B` | counters and flags reset, the session is live |
| 6 | module → lock, activation | `0x25` | see [04-activation.md](04-activation.md) |
| 7 | lock → module, activation ack | `0x25` + ack | `SERIAL_ACTIVATED = 1`, `KEY_NEWLY_GENERATED = 0`, echo, then a product-data request |

Only step 5 means "the lock is listening right now". Steps 1–5 run on a power event and not on a soft
reboot: a rebooted module leaves the link dormant and the lock does not re-initiate on its own.

### The KeyID deadlock

If the lock holds a key id (`1` or higher) and the module's `DOORMAN_KEY` token is empty, the module
loads an `FF`-derived working key, replies, and the lock never acks. The module retries, times out, and
resets the RF interface. The module's own log names it:

```
KeyID > 0 and a doorman_key is not previously generated
```

The generate path only runs for key id `0`, so **no amount of re-powering, re-joining or Zigbee work
recovers this.** The lock has to forget the key id first — a lock reset, or a re-pair. This is exactly
the situation the vendor's "reset the lock before installing a module" instruction exists to avoid, and
it is why a second-hand module and a used lock is a known bad combination.

Do not write keys to test. With a key id held by the lock, a mismatched key sends the module into the
retry loop, and a security lock may read that traffic as tampering and sound the alarm.

## The `0x25` serial frame, byte for byte

The largest frame on the link, and the only one with two CRCs.

```
27 bytes:  cmd 0x25 | class 0xA0 | seq | len 0x15 | 00 00
           slot | code6[6] | 00 × 6 | code3[3] | flag | inner CRC16 | outer CRC16
```

Build order matters:

1. assemble 23 bytes with `len = 0x13`;
2. append the inner CRC → 25 bytes;
3. scramble 21 bytes starting at offset 4 (spare bytes, payload, inner CRC);
4. bump `len` from `0x13` to `0x15`;
5. append the outer CRC over 25 bytes and transmit 27.

Because the length byte changes *after* scrambling, a hand-built frame must reproduce the order exactly.
Do it in the wrong order and the lock waits for `len + 6` bytes that never come.

## Queue, ack, retry

One frame in flight. Every outbound command waits for an ack before the next is sent.

| parameter | value |
|---|---|
| ack timeout | 1000 ms |
| ack timeouts before reset | 4 |
| bad CRCs in a row before reset | 3 |
| rx inactivity timeout | 500 ms |
| queue depth | 10 frames of 40 bytes |
| per-frame retry counter | 3 |
| stay-awake after any serial byte | 1000 ms |
| lock-operation spacing | 400 ms, for serial ids `0x10`, `0x12`, `0x13` |

Exhausting the ack retries sends `0x2A` (**RfmReset**) to the lock and clears
`SERIAL_ACTIVATED`, `SERIAL_WAITING_FOR_ACK`, the queue sequence and the counters.

**An RfmReset is terminal until the next power event.** After it the module stops, and nothing comes
back — no device info, no pairing, no session, no alarms — because the lock does not re-initiate. Any
frame sent after the link has idled (observed: about two minutes) is unacked and costs the link. This is
the single most common way to "break" a working installation: send something after a long quiet period.

The refusal guard is simpler than the rest of this file:

```
enqueue: Ignoring lock operations when not activated
```

While `SERIAL_ACTIVATED == 0`, only serial command `0x10` may be queued. Everything else is dropped
silently, at the module, before the lock ever sees it.

## Message ids

Lock → module (`0x44`, `0x36`, `0x3A`, `0x3B`, `0x25` ack, `0x19` ack, `0x30`, `0x1B`, `0x31`, `0x32`,
`0x38`, `0x3C`, `0x4E`):

| id | meaning |
|---|---|
| `0x44` | device information, carries the key id |
| `0x36` | pairing request |
| `0x21` | encryption info / its ack |
| `0x2B` / `0x2C` | MIC / LIC frames |
| `0x3A` | MIC+LIC frame, 24 bytes |
| `0x3B` | session established |
| `0x25` | activation ack |
| `0x19` | configuration parameter answer |
| `0x1B` | product data: fw, model, hw, api |
| `0x30` | alarm / status report, 10 bytes |
| `0x31` / `0x32` | slot added / removed |
| `0x38` | unknown tag presented at the reader |
| `0x3C` | wrong credential |
| `0x4E` | arm/disarm request |
| `0x2A` | RF interface reset (module → lock, for completeness) |
| `0xFE` | change enable key, 40 bytes, `K32` at offset 6 |

Module → lock (`0xA0`/`0xA8`): `0x18` set parameter, `0x19` get parameter, `0x10`/`0x12`/`0x13` lock
operations, `0x25` activation, `0x21` encryption info, `0x2B`/`0x2C` MIC/LIC, `0x44` device-info reply,
`0x2A` RF reset, `0x4E` arm/disarm answer, `0xFE` key-change reply.

Several ids are catalogued in the firmware with no handler recovered (`0x11`, `0x15`–`0x1A`, `0x2D`,
`0x2E`, `0x39`, `0xFA`) `[open]`.

## What this explains in the field

* A working lock that stops responding after a quiet period, and recovers only on a battery reseat.
* A first pairing that loops forever after a second-hand module was fitted to a used lock.
* Why a keepalive poll makes things worse instead of better: any frame the lock does not answer *right
  now* costs the whole link, and the link is what you were trying to protect.
