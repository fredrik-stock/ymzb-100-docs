# Yale Doorman V2N + YMZB-100 — what we know

A structured write-up of everything this project has verified about the Yale Doorman V2N lock and the
ASSA ABLOY / Datek `YMZB-100` Zigbee module inside it. Written for anyone extending this work or
starting their own.

Background: the module is a black box with no public protocol. Vendor hubs exist (FutureHome, EVA,
Homely) but publish no protocol documentation. Everything here was read from three places: the module's
own UART console and on-air traffic, a module firmware image the vendor distributes, and the vendor's
hub software. Where those disagree with the community's ZCL cluster definition, the device wins.

Provenance: the device work was done on hardware we own, by reading it and nothing else. Vendor
material was analysed read-only. No firmware was written to any device, and nothing was changed in any
vendor service.

This directory stands on its own: every claim is either measured here or attributed in the text. It has
no companion documents, and the only outside material it points at is the two upstream pull requests.

## Status

Working, on one unit: lock, unlock, PIN and tag provisioning, slot clears, the four writable
configuration parameters, the lock's product data, alarm events, and the door state — all over Zigbee
with no vendor hub.

Not working: firmware update (no image for this build), reading back a stored code, the temporary-code
slot, and a handful of protocol corners listed in
[12-open-questions.md](12-open-questions.md).

## Where the code is

Two upstream pull requests, one per stack:

| project | branch | what |
|---|---|---|
| `zha-device-handlers` | `yale-ymzb100` | `zhaquirks/yale/ymzb100.py` — the ZHA quirk, one module plus tests |
| `zigbee-herdsman-converters` | `yale_ymzb-100` | the YMZB-100 block in `src/devices/yale.ts` |

They differ in ways that matter to the user:

| | ZHA quirk (PR) | z2m converter (PR) |
|---|---|---|
| gate key | answers every challenge with a digest for each known key; no setting | same, unless the `enable_key` option pins one |
| integration request | recorded from the `0x25` service call, in memory | device options `integration_slot` / `integration_code`, on disk |
| attaches to a freshly paired, gated unit | no — matched on manufacturer and model, which are Basic reads | yes — fingerprinted on the node descriptor |
| `0x38` tag id (enrolment) | `unknown_tag` diagnostic sensor | `unknown_tag` property |
| slot provisioning | raw `zha.issue_zigbee_cluster_command` calls | `pin_code` / `rfid_code` composites |
| gate diagnostics | none | none |

## Confidence markers

Every non-obvious claim carries one of these. Unmarked statements in tables are verified.

| marker | meaning |
|---|---|
| (none) | Observed on our hardware, read from the vendor's distributed firmware or hub software, or measured against a live unit. |
| `[inferred]` | Follows from the evidence but was never directly observed. Could be wrong. |
| `[vendor]` | A vendor document says so. We did not verify it. |
| `[open]` | Unknown. The file says what would settle it. |

## Read in this order

| file | what |
|---|---|
| [01-hardware.md](01-hardware.md) | The module as an object: identity, board, pinout, console, what each pad does. |
| [02-zigbee-interface.md](02-zigbee-interface.md) | Endpoint, clusters, frame rules, addressing. Start here to talk to one. |
| [03-gate.md](03-gate.md) | The `K32` challenge/response that makes the module deaf until answered. |
| [04-activation.md](04-activation.md) | The `0x25` integration request and why nothing actuates without it. |
| [05-serial-link.md](05-serial-link.md) | The scrambled serial protocol between module and lock. Framing, keys, retries. |
| [06-commands.md](06-commands.md) | Command and payload reference for `0xEACC`, `0x0101`, parameters, status bits. |
| [07-reports-and-alarms.md](07-reports-and-alarms.md) | `0x30` alarm reports, the arm/disarm handshake, error and alarm tables. |
| [08-users-and-slots.md](08-users-and-slots.md) | The slot map, the slot record, tag enrolment, temporary codes, read-back. |
| [09-ota.md](09-ota.md) | OTA identity, the one image available, and why it does not fit this unit. |
| [10-user-guide.md](10-user-guide.md) | **User-facing.** What the five battery cycles do, why the lock is reset first, the "lock not authorized" step, the disarm warning. |
| [11-tooling.md](11-tooling.md) | The bench rig, the CLI harness, capture recipes, and the traps that cost us hours. |
| [12-open-questions.md](12-open-questions.md) | What is still unknown, and the cheapest test for each. |
| [13-end-user-guide.md](13-end-user-guide.md) | **Step-by-step install and operation**, branching ZHA and Zigbee2MQTT. Start here if you just want a working door. |

If you are installing rather than reading: [13-end-user-guide.md](13-end-user-guide.md) is the procedure,
[10-user-guide.md](10-user-guide.md) explains the rituals it contains, and files 02–09 are reference.

## The short version

Three things gate everything, in this order. Skip one and you will see silence and conclude the device
is broken.

1. **The gate.** The module consumes every inbound Zigbee frame until a peer answers its 16-byte
   challenge with `SHA256(challenge ‖ BE16(module_nwk) ‖ K32)`. `K32` is a 32-byte firmware constant;
   two values are known, and which one a unit carries is not readable over the air (two units with the
   same manufacturer code `0x101D` use different ones depending on firmware build). Gated means deaf,
   not mute: it still transmits. See [03-gate.md](03-gate.md).
2. **The activation.** `0xEACC` command `0x25` makes the lock accept the module and the code in the
   payload becomes a real user PIN. The lock only acks it while its serial session is fresh, and it
   opens that session only on a power event. See [04-activation.md](04-activation.md).
3. **The serial link.** Module and lock speak a scrambled, CRC'd, ack-per-frame protocol with two keys
   and a session handshake. Any unacked frame kills the link until the next power event. See
   [05-serial-link.md](05-serial-link.md).

## Secrets

Nothing here contains a credential. Slot contents, tag ids, install codes and PINs are referred to as
`<house PIN>`, `<tag id>`, `<install code>`. `K32` is *not* a secret in that sense: it is a
platform-wide constant that ships inside vendor firmware and was read from the module's own console.
Both known values are published below and in [03-gate.md](03-gate.md).

## How to help

The gaps that would move this furthest, in order:

1. **The lock's service/integration manual.** Its tables 7 (error codes, p 41) and 8 (alarm types,
   p 45) are the only authoritative source for two enumerations the module formats but never
   interprets. Ask a Yale/Datek dealer, Verisure, or the EVA/Onics support channel.
2. **Confirm what selects the gate key.** Two units with the same manufacturer code `0x101D` carry
   different keys (`49.0.101.80` → EVA, `48.0.101.80` → `TABLE32`); whether the firmware build, region or
   provisioning decides it is unknown. A third unit's `custom get_enable_key` or OTA version settles
   whether the split is by build, and a second console read of an EVA module whether EVA's value is a
   single constant.
3. **An EVA or Homely hub build.** FutureHome's is analysed here. The other two would show whether
   their gate keys differ and how they drive the sharp edges.
4. **A serial capture from your own working lock.** Two wires plus a UART decode settles the `0x4E`
   answer domain, the `DL_LOCK` serial opcode, and what triggers `change enable key`.

# References

External references included documentation, guides, and sites that sell these Zigbee modules:

- Zigbee2MQTT device discussion on "YMZB-100" Zigbee module for Yale Doorman locks made by Assa Abloy:
  - https://github.com/Koenkk/zigbee2mqtt/discussions/23915
- PR for YMZB-100 zigbee-herdsman converter to add initial support to Z2M:
  - https://github.com/Koenkk/zigbee-herdsman-converters/pull/14157
- PR to add ZHA Device Handler quirk for Yale YMZB-100 Doorman lock module for native Home Assistant:
  - https://github.com/zigpy/zha-device-handlers/pull/6007
- https://evasmart.no/produkter/trygghet/modul-yale-doorman-dorlasmodul
  - https://hjelp.evasmart.no/hc/en-us/articles/6327009984657-V2N-Installation-Guide-Zigbee-Module
- https://www.homely.no/produkter/kommunikasjonsmodul-yale-doorman/
- https://www.larmify.se/products/yale-lasmodul-larmify
  - https://www.larmify.se/pages/yale-doorman-l3-dorrlas
- https://support.futurehome.no/hc/en-no/articles/360021021057-Yale-Doorman-Zigbee-Module
  - https://support.futurehome.no/hc/sv-se/articles/360021021057-Modulen-Yale-Doorman-Zigbee
- https://www.securitydoctorscr.com/en/products/modulo-zigbee-11350-ymf-ydf-marca-yale
- https://www.yalehome.com/ae/en/products/smart-door-locks/accessories/zigbee-module
