# 13 — End-user guide: from a boxed module to a working door

A complete walkthrough, start to finish, for Home Assistant users. Two branches — **ZHA** and
**Zigbee2MQTT** — because they need different code and one of them needs a bootstrap step.

Short explanations of *why* a step exists are in italics and marked **Why**. The long versions are in
[10-user-guide.md](10-user-guide.md).

Read this first:

* This is reverse-engineered software on a device with no public protocol. It works, but it has sharp
  edges, and the sharpest is that **the module ignores you completely until one specific handshake
  succeeds**. Silence is the normal presentation of "not done yet".
* You can brick your access to the door, in the sense of locking yourself out of code management,
  by wiping the slot table. The safety notes at the bottom are not decoration.

---

## Part 0 — What you need

| item | notes |
|---|---|
| Yale Doorman V2N with the YMZB-100 module fitted | the module is a PCB in the battery compartment |
| Home Assistant with a Zigbee coordinator | any coordinator. ZHA or zigbee2mqtt, not both at once |
| The code you want as the integration code (the vendor uses six digits; five also works) | *it becomes a real user PIN on the lock* |
| A free PIN slot | default is slot 1. Check what your lock already holds |
| A blank tag, if you want tag access | any 13.56 MHz Yale key tag |
| Optional: a USB-TTL UART at 3.3 V | only for the ZHA bootstrap and for diagnostics. Must be **battery-powered** if the module stays in the lock |

## Part 1 — Know the gate key situation

The module will not answer a single read until you hash its challenge with the right 32-byte constant.
Two values are known, and which one your unit carries **cannot be read from it**: two units in the field
with the same node-descriptor manufacturer code (`0x101D`) use different keys, one on firmware
`49.0.101.80` (EVA value) and one on `48.0.101.80` (`TABLE32`). What selects the value — build, region,
provisioning — is `[open]`.

| key | exposed as |
|---|---|
| EVA value | `eva` |
| FutureHome `TABLE32` | `futurehome` |

Both values are published in [03-gate.md](03-gate.md#k32--what-it-is-and-where-it-lives). They are
platform constants, not per-unit secrets.

**You do not have to choose.** Both implementations answer every challenge with a digest for each known
key. That is safe: a digest that does not match is consumed by the module, logged as
`ERROR: non matching sha` and otherwise ignored, and the challenge stays open for the next one.

| stack | how |
|---|---|
| ZHA quirk (the PR) | answers with both keys; no setting |
| z2m converter (the PR) | answers with both keys when `enable_key` is unset; the option (`eva`, `futurehome`, or 64 hex characters) pins the key if you want |

If you do pin a key and pick wrong, the symptom is a gate that never opens: challenges keep arriving
about every 60 s forever. With the right key there is one challenge per power event and then silence.

*Why there is no handshake for it: the key is not discoverable over the air and nothing negotiates it.
A wrong key is silence, and no Zigbee command can repair it.*

One case still needs thought: a **Datek-coded (`0x1337`) module** is not matched by either PR
fingerprint/filter, even though both answer with its key. Such a unit needs its gate opened once by
something else (a vendor hub or the console) before either stack will attach to it.

## Part 2 — Reset the lock, if it has ever had a module before

**Skip this only if the lock is new or has never been paired with any module.**

If your lock has been used with a FutureHome/EVA/Homely hub, or with a different module, do the vendor
reset:

1. Open the door. It must be open, and stay open.
2. Remove the batteries from the lock.
3. Take off the plastic cover over the inner side.
4. Unscrew the two upper and two lower screws to loosen the cover.
5. Detach the inner part from the backplate and change the position of the Easy/Advanced switch.
6. Insert all the batteries.
7. When the lock's voice prompt asks for a master PIN, enter it on the keypad and press the physical
   `P` button on the inside of the lock.
8. Screw the lock back together.

Notes:

* The switch position is **irrelevant** — the lock enters Integrated Mode by itself when a module is
  present. It is part of the ritual, not a mode selector.
* **The door must be open** for this reset. *Why: the vendor requires it so the bolt is not driven
  against a closed frame. It applies to the lock reset only, not to pairing.*
* The two vendors disagree on step 7: EVA says set a master PIN, FutureHome says ignore the prompt
  and continue. Either works for the Zigbee path — see [10-user-guide.md](10-user-guide.md). One field
  attempt answered the prompt with arbitrary six digits and the integration still announced itself; a
  failed attempt left the lock stuck in the prompt, and recovery was to redo the reset (module out, lock
  reset, master PIN on the keypad) and repeat the procedure. Entering a real six-digit master PIN is the
  reliable way through.
* **Do this reset with the module fitted** (step 5/6, module seated before power-up). Resetting with the
  module out leaves the module and lock serial keys mismatched, and then nothing on the Zigbee side says
  so: the gate opens, `0x3B` arrives, `0x25` is sent and simply never acknowledged.
* Previously registered codes and tags may be invalidated, because the integration now owns code
  management.
* Write down the codes and tags you care about before you start.

*Why the reset is mandatory: the lock and module share a 16-byte serial key. A lock that has already
paired with a module expects the module to hold that key; a different module does not, and the pairing
then loops forever with no way out from the Zigbee side. Resetting the lock clears its key id, which
lets your module generate a fresh key.*

If you are using a **second-hand module with a second-hand lock**, reset the lock with the module fitted.
That single action resolves the deadlock.

## Part 3 — Pair the module

### ZHA

1. Settings → Devices & Services → ZHA → **Add device**. Permit join opens.
2. Power-cycle the module: pull it out and push it back in. One blink.
3. Wait for the device to appear. It will appear as an unsupported or nameless device, and the interview
   will stop at the Basic reads.

### Zigbee2MQTT

1. Enable permit join (UI or `zigbee2mqtt/bridge/request/permit_join`).
2. Power-cycle the module.
3. It joins, and the interview fails at the Basic reads (`genBasic modelId` timeout).

### Both

* A **reseat** keeps the module's network and does a secured rejoin. Use this normally.
* If the module refuses to join — typically because it is still on another network — use the vendor's
  five-battery-cycle procedure instead: remove and reinsert the **top** battery five times, quickly.
  *Why: it trips the module's own factory-reset branch, so it leaves the old network entirely and joins
  fresh. A single blink is the documented success indication, not a failure.*
* The failed interview is expected. *Why: the module consumes every inbound frame until the gate is
  answered, and a Basic read is an inbound frame.*

## Part 4 — Install the integration code and open the gate

### ZHA

The quirk is the `zhaquirks/yale/ymzb100.py` pull request against `zha-device-handlers`. Once it is in
a release, installing it means nothing more than updating Home Assistant.

1. While the PR is pending, install it yourself. Put the single module where ZHA loads custom quirks:

   ```yaml
   # configuration.yaml
   zha:
     custom_quirks_path: /config/zha_quirks
   ```

   ```bash
   # copy zhaquirks/yale/ymzb100.py from the PR branch to /config/zha_quirks/ymzb100.py
   # then restart Home Assistant
   ```

   It has no relative imports, so a single file at the root of that directory loads. Match the branch to
   your Home Assistant release: it targets `zha-device-handlers` `dev`, and the builder API it uses may
   be newer than the one your release ships.

2. There is no key file and no setting to make: the quirk answers every challenge with a digest for
   each known key.

3. **Bootstrap the gate once.** This is a real limitation, not a step you did wrong: the quirk is
   matched on manufacturer and model, which are Basic reads, which the gate blocks. So a module that has
   never been seen with an open gate cannot attach the quirk by itself. Three ways out, in order of
   practicality:

   * **Open it with zigbee2mqtt first.** Pair there with the converter from the section below (its
     fingerprint is the node descriptor, so it attaches with no identity at all), let it answer the
     challenge, then move the coordinator back to ZHA and re-interview before the module reboots. The
     module keeps its network and the gate stays open until it reboots.
   * **Open it from the module's console.** `custom set_enabled 1` on the UART, then re-interview within
     that boot. See [01-hardware.md](01-hardware.md#the-console) for the pads.
   * **Borrow a vendor hub** and let it open the gate once.

   *Why: gate state lives in RAM and is per boot. Anything that power-cycles the module re-closes it —
   which is fine once the quirk is attached, because the quirk answers every challenge.*

4. With the gate open, **re-interview the device** in ZHA. Manufacturer and model now read
   `ASSA ABLOY` / `Yale YMZB-100`, and the quirk attaches.

   A bootstrap quirk with no manufacturer/model and a node-descriptor filter would remove this step.
   ZHA's registry has a wildcard path for exactly that: a quirk registered without a signature is
   tested against every device by its filter alone. It is not written yet; contributions welcome.

5. From now on the quirk answers every challenge by itself. You should not need step 3 again, even
   after a reseat.

### Zigbee2MQTT

The converter is a block in `src/devices/yale.ts` in the `zigbee-herdsman-converters` PR. Once that
is merged, updating z2m is enough.

1. While the PR is pending, take the file from the branch and load it as an external converter:

   ```bash
   # copy src/devices/yale.ts from the PR branch over your zigbee-herdsman-converters copy,
   # or apply the PR's diff, then build z2m's converters as usual
   ```

   The block is self-contained and adds no dependency, so applying it to your checkout is the whole
   install. There is no separate bundle to drop in.

2. Enable external JS in `<z2m data>/configuration.yaml` if you use the bundle (a freshly generated
   file has it off):

   ```yaml
   advanced:
     enable_external_js: true
   ```

3. Set the device options. The converter fingerprints the **node descriptor**, so it attaches to a
   freshly paired, still-gated module with no identity and opens the gate by itself:

   ```yaml
   devices:
     '0x680ae2fffe6bacd8':
       integration_slot: 1        # 0..19; the code becomes a real user PIN here
       integration_code: '123456' # 5 or 6 digits
       # enable_key: futurehome   # optional; unset answers both known keys
   ```

   `integration_slot` and `integration_code` are the integration request itself: editing them re-sends
   it, and it is re-sent after every challenge answer and every `0x3B` session report, so a reseat
   self-activates. `enable_key` (`eva`, `futurehome`, or 64 hex characters) only narrows the gate answer
   to one key; leave it out and every known key is answered.

4. Restart z2m. Delete `<z2m data>/external_converters/node_modules` first if it exists — the stale
   symlink makes the second start silently skip an external converter.

5. The module's challenge arrives within about a minute and the converter answers it. Re-interview to
   complete identity. *Why: the first interview ran while the gate was closed, so model ID and Basic
   attributes are missing.*

6. Watch for the integration to announce itself (Part 5): the request goes out once the gate opens and
   again on every session event. Reseat the module once if it does not.

## Part 5 — Commission the lock (the "lock not authorized" step)

This is the step the vendor app calls *"tap lock not authorized → set a 6-digit pin-code → wait for the
authentication to complete"*. It is `0xEACC` command `0x25`.

### ZHA

Send `0x25` once through the cluster. The quirk records it and re-sends it on every session event:

```yaml
service: zha.issue_zigbee_cluster_command
data:
  ieee: 68:0a:e2:ff:fe:6b:ac:d8
  endpoint_id: 1
  cluster_id: 60108          # 0xEACC
  cluster_type: in
  command: 37                # 0x25
  command_type: server
  params:
    payload: [1, 0, 0x12, 0x34, 0x56, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255]
```

Seventeen bytes: slot, `0x00`, the code as three BCD byte pairs, then twelve `0xff`. A five-digit code
pads its last digit with an `0xf` nibble.

**The recorded request is in memory.** After a Home Assistant restart it is gone, so a module reseat
will leave the lock unactivated until you send the service call once more. Nothing is logged about the
code; it stays in the cluster object, not in a file.

### Zigbee2MQTT

The request comes from the device options set in Part 4 (`integration_slot`, `integration_code`); there
is no payload to send and nothing to trigger. z2m sends `0x25` after every challenge answer and every
`0x3B`, and again when the options change, so editing the options is the send button. Because the slot
and code live in `configuration.yaml`, a z2m restart does not lose them and a module reseat still
self-commissions.

### Both

What you should see, in order:

1. the lock's serial session comes up (only visible in logs);
2. the module reports `0x3B` session established;
3. your integration re-sends `0x25`;
4. the lock acks; product data arrives (lock firmware, model, hardware, API version);
5. the configuration parameters become readable.

If nothing arrives: reseat the module and wait. *Why: the lock only acks the request while the serial
session from its last power event is fresh. That is why the request is re-sent on every session report
rather than once.*

**The code you put in the payload is now a real user PIN in that slot and will open the door.** Pick the
slot deliberately. Slot 1 is the conventional choice; it is what the vendor hub does.

Once integrated the lock **ignores further `0x25`**: what is sent later does not change the stored code.
Changing the integration code therefore means redoing the lock reset (Part 2) with the new code set
first.

## Part 6 — Set the parameters

All four writes take effect on the lock and are not acknowledged, so read them back to confirm.

| parameter | ZHA entity | z2m property | recommended |
|---|---|---|---|
| `0x12` `part_alarm_enabled` | "Part alarm enabled" | `part_alarm` | **`off`** |
| `0x01` `silent_mode` | `silent_mode` | `volume` | your taste: quiet / low / high |
| `0x05` `language` | `language` | `language` | EN / DA / NO / SV |
| `0x10` `arm_hold_time` | `arm_hold_time` | not exposed — `setParameter` through `zclcommand` | wire units are 100 ms; `30` = 3 s |
| `0x02` `auto_relock` | `auto_relock` | `auto_relock` | on = `0xff`, not `1` (z2m's entity shows ON/OFF) |
| `0x11` `alarm_mode` | `alarm_mode` | `alarm_mode` | **will not work on a V2N.** Read and write are both refused |

z2m's parameter entities are enums with names instead of numbers: `volume: silent|low|high`,
`language: english|danish|norwegian|swedish`, `alarm_mode: off|home|away`, `part_alarm: ON|OFF`.

*Why `0x12` matters: with it on, every code or tag unlock makes the lock run its part-alarm exchange,
wait about nine seconds for an answer no standalone lock can get, and announce "disarming failed, alarm
might still be active". With it off, unlock is immediate and silent. The vendor's own comment on this
parameter reads the opposite way; go by the measured behaviour.*

**Re-check `0x12` after any lock-side reset.** It is a lock setting and a reset may not preserve it.

## Part 7 — Add codes and tags

### ZHA

ZHA has no text platform, so codes go in as service calls. The quirk exposes no slot entities: it is an
action surface, because nothing can be read back from the lock.

If you want a form instead of hand-editing service calls, put the calls below into a script of your own
(`script.door_manage_user` with fields for action, credential kind, slot and code) and call it from a
dashboard. That is all the vendor app's "door access" screen is doing underneath.

The raw calls (all `cluster_id: 257`, `cluster_type: in`, `command_type: server`):

```yaml
# add or update a PIN
service: zha.issue_zigbee_cluster_command
data:
  ieee: 68:0a:e2:ff:fe:6b:ac:d8
  endpoint_id: 1
  cluster_id: 257
  cluster_type: in
  command: 5            # 0x05 set_pin_code
  command_type: server
  params: {user_id: 2, user_status: 1, user_type: 0, pin_code: "987654"}
```

```yaml
# add or update a tag — the id is the one the module reported on 0x38
  command: 22           # 0x16 set_rfid_code
  params: {user_id: 12, user_status: 1, user_type: 0, rfid_code: "1744304f"}
```

```yaml
# clear one slot
  command: 7            # 0x07 clear_pin_code, params: {user_id: 2}
  command: 24           # 0x18 clear_rfid_code, params: {user_id: 12}
```

The two code fields are **hex strings of the packed bytes**, not the digits you type:

| what you want | what you send |
|---|---|
| PIN `987654` | `pin_code: "987654"` → bytes `98 76 54` |
| PIN `1234` | `pin_code: "1234"` → bytes `12 34` |
| tag id `17 44 30 4f` | `rfid_code: "1744304f"` |

A byte list works too (`[0x98, 0x76, 0x54]`). Both fields are length-prefixed octet strings on the
wire; that is the whole reason the quirk replaces zigpy's `CharacterString` typing for them.

### Zigbee2MQTT

```bash
mosquitto_pub -t zigbee2mqtt/0x680ae2fffe6bacd8/set \
  -m '{"pin_code": {"user": 2, "pin_code": "987654"}}'
mosquitto_pub -t zigbee2mqtt/0x680ae2fffe6bacd8/set \
  -m '{"rfid_code": {"user": 12, "rfid_code": "1744304f"}}'
```

Clearing uses the legacy one-byte delete (`0xEACC` `0x01`), the right path for this lock firmware; an
empty `pin_code` or `rfid_code` clears the slot. Slot ranges are enforced: PIN slots 0–9, tag slots
10–19.

### Slots

| range | holds | length |
|---|---|---|
| `0`–`9` | PIN | 4 or 6 digits |
| `10`–`19` | tag | 4 raw bytes |
| `20` | temporary PIN | 4 digits, and see the warning below |

### Enrolling a tag

1. Present the tag at the lock's reader while it is **not** enrolled.
2. The lock emits `0xEACC` `0x38` with the id it read.
3. Write that id to a free tag slot with `0x16`.
4. Tap again. The door opens and the action reads `tag_unlock` with the slot number.

Both implementations surface that id: the ZHA quirk as the `unknown_tag` diagnostic sensor, z2m as the
`unknown_tag` property. Copy it into the `0x16` write above. If it stays empty the frame did not decode:
capture it from the log instead (ZHA: `ssh root@homeassistant 'ha core logs' | grep -i '0x38\|unknown'`).

*Why: the module and the hub cannot read a tag. The lock is the only reader, and `0x38` is it telling you
what it saw. A phone's NFC reading of the same tag was one nibble off in our test.*

### What will not work

* **Temporary / 1-day code.** A write to slot 20 with 4 digits is accepted and the code is then refused
  at the keypad. The panel's own registration writes expiry state that no hub verb can express.
* **Reading a code back.** `get_pin_code`, `get_rfid_code` and `get_user_status` are not implemented by
  this module. A write is confirmed only by the lock's `0x31`/`0x32` report, and a code is confirmed only
  by the keypad.
* **Tag + PIN on one access.** A PIN slot is ≤ 9 and a tag slot ≥ 10, so one slot cannot hold both.
* **A name or a timestamp.** Never sent to the lock.

## Part 8 — Verify

| check | expected |
|---|---|
| lock / unlock from HA | bolt moves, and DoorLock attribute 0 follows |
| a code entered at the keypad | door opens immediately, no voice line (needs `0x12 = 0`) |
| the action sensor after that | `keypad_unlock` |
| the tag | `tag_unlock` |
| lock versions | firmware `2.1`, model `V2x`, hardware `0.1`, API `2.0`. ZHA exposes them as entities; z2m's rewrite declares no `0x1B` response, so there they are only visible in the frame log |
| battery | a **low-battery** bit and nothing else. There is no percentage |
| the lock entity | flips with the alarm, not on a poll. ZHA writes the alarm-implied lock/door state into the DoorLock cache and only reconciles with a debounced read |

Which slot *opened the door* is only partly visible. The `0x30` level byte carries it, and neither PR
publishes it: z2m publishes `action` and `state` from the alarm table, ZHA exposes no slot field at all.
Reading the level byte out of the frame log is the workaround.

*Why there is no battery percentage: the module never answers that attribute. The only battery signals
are status bit 7 and the `0xA7` `replace_now` event. ZHA does read `battery_voltage` (about 6.0 V for
fresh AA cells) into the PowerConfiguration cluster cache, but no entity uses it.*

## Part 9 — Living with it

**After a module reseat.** Normally nothing to do. The module reboots, the gate closes, your integration
answers the challenge, the lock opens a fresh serial session, the module reports `0x3B`, and the
integration re-sends `0x25`. Self-activating.

The exception is ZHA after a Home Assistant restart: the quirk keeps the request in memory, so the
sequence runs but the last step has nothing to re-send. Send the `0x25` service call once more. z2m
keeps the request in `configuration.yaml`, so its reseats stay automatic.

**After a lock reset.** Codes and tags may be gone. Fit the module, power the lock, complete the master
PIN prompt, let the module join, and re-commission (`0x25`, Part 5). The serial pairing re-establishes
itself: the reset lock asks with key id 0, so the module generates a fresh key and stores it. Re-check
`0x12 = 0` afterwards. **The reset must be done with the module fitted** — without it the module and
lock serial keys stay mismatched and `0x25` is silently ignored.

The integration code is fixed by the first successful integration: the lock ignores `0x25` afterwards,
so changing the code means another lock reset with the new code set first.

**If the lock stops responding.** Reseat the module. *Why: any frame the lock does not answer kills the
serial link until the next power event. The link is not self-healing.*

**Do not poll.** A timer that reads a parameter "to keep it alive" will eventually land while the lock is
busy, time out, and reset the link. React to the module's own frames instead.

**Do not leave a mains-powered UART attached.** A UART that shares ground with a floating
battery-powered lock kills the module↔lock link within minutes.

**Do not turn on debug logging while writing a real PIN.** `zigpy` prints the code field at debug level.

## Part 10 — Troubleshooting

| symptom | cause | fix |
|---|---|---|
| Device pairs, every read times out, no model ID | gate closed | wrong key, or the ack is not being sent. Both PR implementations answer with every known key unless `enable_key` pins one; if the gate still never opens the module carries another key |
| Only `0xFE` challenges and `0x30` reports on air, forever | normal gated behaviour | not a fault; open the gate |
| `0xEACC` frames are "unknown cluster" in your stack | the module never declares it | add the cluster locally, or use the quirk/converter |
| Reads work, commands do nothing, parameters silent | `SERIAL_ACTIVATED` is 0 | send `0x25` on a fresh session; ideally re-send on every `0x3B` |
| `0x25` sent, four timeouts, then nothing at all | lock session stale, or wrong code | reseat the module, send within seconds |
| `0x25` sent, no ack, no product data, gate open | lock reset with the module out, or module from another lock | redo the lock reset with the module fitted |
| Changing the integration code has no effect | the lock ignores `0x25` once integrated | redo the lock reset with the new code set first |
| Activation worked, then stopped after minutes | an unacked frame reset the link | reseat the module |
| Codes work at HA but the door is slow and talks | `0x12 = 1` | write `0x12 = 0` |
| `alarm_mode` entity is always empty | `0x11` is unavailable on the V2N | ignore it |
| Battery entity says `unknown` | no percentage attribute exists | watch the low-battery bit and the `0xA7` event |
| Firmware update entity shows no version | the module is the OTA client, not a server | nothing; OTA cannot be done on this unit anyway |
| Lock entity state lags behind the physical lock | the module never reports attributes 0/3 | read them after each alarm (both PRs write the alarm-implied state into the DoorLock cache; a read only reconciles) |
| A tag write returned Success but the tag does not open the door | the lock refused the record | check the `0x31` error byte |
| Action flips to `door_comm_error` every minute | that is the module↔lock heartbeat, not a door event | suppress `0xB1`/`0xB3`/`0xB4` from the action field |
| A slot you wrote vanished | the record never landed, or something cleared the table | you cannot read back; test at the keypad |
| ZHA: a module reseat no longer activates the lock | the recorded `0x25` was lost in a Home Assistant restart | send the `0x25` service call once more |
| ZHA: the quirk never attaches, even with the gate open | the unit's manufacturer code is not `0x101D` | see Part 1; the filter excludes a Datek-coded module |

## Part 11 — Safety

* **Know your live credential slots.** On our unit slot 1 is the house PIN and slot 14 is a working tag.
  Both are deliberately excluded from every automated surface. Do the same.
* **`clear_all` is destructive and unconfirmed.** It wipes every code and every tag, including the ones
  you use to get in.
* **You cannot read back what is in a slot.** If you disable or overwrite the only working credential,
  the lock still works with the thumbturn and the key cylinder — but the code path does not.
* **Keep the lock's master PIN and a mechanical key available** until you have verified a code opens the
  door from outside.
