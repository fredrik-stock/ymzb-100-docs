# 11 — Bench, captures, and the traps

Everything here is optional. A coordinator, the gate key, and one integration request will get you a
working lock. This file is for the parts that cost us hours, and for what a program that speaks this
protocol needs to be able to do.

## What you need, minimum

| item | note |
|---|---|
| a Zigbee coordinator | any. Verified on an EmberZNet ZBT-1 with both ZHA and zigbee2mqtt |
| a YMZB-100 in a Doorman V2N | a second-hand one is fine if the lock was reset |
| the gate key(s) | see [03-gate.md](03-gate.md). Both known values are published; which one a unit carries is not readable from it |
| something that speaks `0xEACC` | a quirk, a converter, or raw ZCL through the coordinator's API |

Nothing else. The console bench below is a convenience, not a requirement.

## The console bench

Wire `POGO1` (3.3 V) and `POGO5` (GND) to a **battery-powered** UART at 115200 8N1, `POGO2`
(QFN48 pin 1, PF0/module TX) to the UART's RX and `POGO3` (pin 2, PF1/module RX) to its TX. One
reader, one writer:

```bash
cat /dev/ttyAMA0 > /tmp/module.log &
printf 'custom dump_vars\r\n' > /dev/ttyAMA0
```

Rules that save time:

* any received byte wakes the module for ~2 minutes; `custom stay_awake 600` extends it;
* the CLI drops commands and answers `No such command` when it resets state — sleep 2–3 s between
  commands;
* `option print-rx-msgs` prints every received frame, which is the fastest way to prove a Zigbee send
  reached the module.

**Never attach a mains-powered UART while testing the lock link.** A UART Pi is earthed; the lock floats
on batteries. Sharing ground, or paralleling a bench supply onto the lock-side rail, kills the module↔lock
link within minutes. Use a battery pack for the UART, or disconnect it.

## SWD on the Pi

The same `POGO2`/`POGO3` pads are `SWCLK`/`SWDIO`; `POGO4` is the active-low `RESETn`. A Pi 2B can
drive SWD with OpenOCD's `bcm2835gpio` adapter (POGO2→GPIO24/physical pin 18, POGO3→GPIO23/pin 16,
POGO4→GPIO8/pin 24, POGO5→GND/pin 6). The running firmware configures `PF0` as UART TX and holds the
debug port off; hold reset low, start OpenOCD, and release reset after ~60 ms to catch the core
before UART initialization. The actual flash/NV contents are not reproduced here; treat dumps as
device secrets.

## Running the firmware in Renode

The module image (`doorman_flash.bin`) also runs under Renode on an EFR32MG13P memory map (512 KB flash,
64 KB RAM). That is how the part was pinned down, and how the code paths that never touch a log were
read: the exact gate compare and its failure path (no state change on a mismatching digest), the boot
sequence, and which peripheral addresses are actually used. The console and on-air traffic remain the
reference for anything they can show.

## What a harness has to do

Writing your own is unremarkable; the protocol is small. Four primitives cover everything in these
documents:

| primitive | detail |
|---|---|
| send one cluster-specific command | any cluster id, any command id, a raw payload. The coordinator APIs that take a numeric command id and a byte list are enough; you do not need a cluster definition |
| read one attribute | for the standard clusters only (`0x0000`, `0x0001`, `0x0101`), including the three writes `0x0101` needs |
| decode inbound frames | `0xEACC` ids `0x19`, `0x1B`, `0x25`, `0x30`, `0x31`, `0x32`, `0x38`, `0x3B`, `0x4E`, `0xFE`; `0x0101`; `0x0019`; the ZCL globals |
| compute the ack | `SHA-256(challenge ‖ BE16(nwk) ‖ key)`, 16 in, 32 out |

Two rules for anything that transmits: make the dry-run the default, and print the frame you *think*
you built before sending it. Half of the debugging on this device was a frame that differed from the
intent by one byte.

One finding worth inheriting: verify an ack by looking at the module's next behaviour, not by the
API's return value. Every stack reports "sent" for a frame the module consumed and dropped, and a
sleepy end device reports nothing back.

## Capture recipes

**Alarm matrix.** Every physical event produces a `0x30`. If your integration publishes the raw fields
(an early z2m converter published `doorman_alarm_type`, `doorman_alarm_level`, `doorman_error_code` and
`doorman_status_bits`; the upstream rewrite dropped them), HA's history API keeps every change with a
timestamp, so nothing is missed while you are at the door:

```bash
START=$(date -u -d '15 minutes ago' +%Y-%m-%dT%H:%M:%SZ)
curl -s -H "Authorization: Bearer $HA_TOKEN" \
  "http://homeassistant:8123/api/history/period/$START?filter_entity_id=sensor.x_alarm_type,sensor.x_alarm_level&minimal_response"
```

That is the cheapest path to filling the type/level table in [07-reports-and-alarms.md](07-reports-and-alarms.md).

**Frame transcripts.** Turn on the coordinator's frame logging and keep it as newline-delimited JSON:
one object per frame, with the raw hex, the cluster, the command and the sender's short address. That
is the format that makes a capture portable, and the one that survives being handed to someone else.
Two things to record that the on-air data does not carry: the module's network address at the time
(it is hashed into every ack, so a stale one explains a mystery) and whether the module had just
transmitted (which is when it is awake).

**Raw ZCL without any definition.** Both ZHA and z2m can issue a cluster command by id:

```yaml
service: zha.issue_zigbee_cluster_command
data:
  ieee: 68:0a:e2:ff:fe:6b:ac:d8
  endpoint_id: 1
  cluster_id: 60108      # 0xEACC
  cluster_type: in
  command: 37            # 0x25
  command_type: server
  params: {payload: [1, 0, 18, 52, 86, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255, 255]}
```

Two details: `command_type: server` selects the direction table (what a hub sends), and HA sets the
manufacturer code for a manufacturer cluster, so the frame goes out with frame control `0x03`. That
works for commands once the gate is open; the **gate ack** must not carry a manufacturer code, which is
why a real integration needs code, not a service call.

## Traps

### zigbee2mqtt

| trap | symptom | fix |
|---|---|---|
| `external_converters/node_modules` symlink | converter silently not loaded on the second start (`EEXIST`) | delete the symlink before each start |
| definition resolution order | a device already in the database resolves before external converters load | restart, or publish `bridge/request/converter/save` with the same content to force a re-resolve |
| interview substitutes a temporary definition | `No converter available` during an interview attempt | retry after the interview |
| fingerprint-only definitions | `{ieeeAddr: /^0x…$/}` does not match a modelID-less device in some zhc versions | fingerprint the node descriptor, or match on the IEEE address with a converter that is re-resolved after a save |
| response topic prefix | subscribing to the naive topic times out | read the log |

### Coordinator swap

Moving the same stick between hosts can make `zigbee-herdsman` decide the network does not match its
config, wipe the tokens and form a new network. The usual cause is **ext-PAN byte order**: bellows/ZHA
report the 8 bytes one way and the NCP reports them reversed after a coordinator swap. Everything else
(channel, PAN id, network key) matches. Keep a ZHA network backup before moving a stick.

### Home Assistant / ZHA

* `custom_quirks_path` is validated with `cv.isdir`, so a path that does not exist yet is a config error,
  not a warning.
* A quirk directory is loaded with `pkgutil.walk_packages`, which executes **every** module in the
  package. Only `__init__.py` may have import side effects.
* A service-side attribute read (`zha/devices/clusters/attributes/value`) does **not** populate the
  cluster cache, so the lock and battery entities stay stale. Use the cluster's own `read_attributes`.
* The module answers no `battery_percentage_remaining`, so the battery entity stays `unknown` no matter
  what you do.

### Debug logging leaks codes

`zigpy.zcl` at debug prints `Sending request: set_pin_code(...)` with the code field in it. Do not
provision a live PIN with debug logging on.

### Polling kills the link

Do not keep the module warm with a timed read. A read every 25 s kept the activation alive for a couple
of minutes and then one poll landed while the lock was busy, timed out three times, and triggered the RF
reset that killed the link it was meant to protect. If you want a liveness signal, react to the module's
own frames.

### Log volume

With frame logging off, a received frame leaves **no** log line at all. The integration's attribute
timestamps become the only record, and debug levels are runtime-only, so a restart silently turns frame
logging off. A suspiciously small log across hours is that.

## Where the implementations live

Two upstream pull requests, one per stack. Both are self-contained changes, and both carry tests that
run without hardware.

| project | branch | what it adds | suite |
|---|---|---|---|
| `zha-device-handlers` | `yale-ymzb100` | one quirk module under `zhaquirks/yale/` plus its tests | `pytest` |
| `zigbee-herdsman-converters` | `yale_ymzb-100` | the YMZB-100 block in `src/devices/yale.ts` | `npm test` |

The quirk's tests assert the `0xFE` ack bytes against a captured digest, check that every challenge is
answered with a digest per known key, and decode captured module frames. The converter's suite loads
every definition, so it validates the block's shape rather than its behaviour. Neither can prove
anything about a real lock — that still needs the door.
