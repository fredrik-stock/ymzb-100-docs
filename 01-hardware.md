# 01 — Hardware

The module is a small PCB that slides into the lock's battery compartment and is fed from the lock.
It is not a user-serviceable part and has no buttons: pairing and reset are done by reseating it or by
cycling the lock's top battery.

## Identity

| fact | value |
|---|---|
| model (Basic `0x0005`) | `Yale YMZB-100` |
| manufacturer (Basic `0x0004`) | `ASSA ABLOY` |
| manufacturer code (ZDO node descriptor) | `0x101D` |
| OEM | Datek AS, part of Onics together with Develco Products |
| PCB | `DATEK AS` / `DP-AARFM2-EL-REV8`, silkscreen date `20191202` |
| label number | `706678113000` |
| radio | bare Silicon Labs **EFR32MG13P732** on a Datek shielded daughterboard (`Radio`/`Datek`/`2017`); marking `EFR32MG13P732HG 1932C01079` |
| SoC package | EFR32MG13P732F512GM48: QFN48 7×7 (12 pins/side), 512 KB flash, 64 KB RAM, 31 GPIO, 2.4 GHz only |
| reference crystal | 38.4 MHz, discrete |
| Zigbee stack | EmberZNet 6.5.5 GA, build 432 |
| device type | sleepy end device |
| power | from the lock's battery compartment |

Two negative results worth keeping:

* The **model identifier is a compile-time string** in the module firmware, the same on every unit of
  that build, whatever brand sold it. There is no partner or brand field on the module. Brand lives in
  the cloud app and the sales channel, not in the device.
* The **part number is EFR32MG13P732F512GM48**, confirmed from the package marking after removing
  the sticker: `EFR32MG13P732HG 1932C01079`. The earlier `P733` guess was wrong — `732` is the
  2.4 GHz-only transceiver (no sub-GHz radio), `H` = 512 KB flash, `G` = −40…85 °C, QFN48. The
  firmware-used perimeter pins are unchanged; the 732 uses pins 19–21 for PD10–PD12 where the 733
  has sub-GHz RF. The part matters for SWD flashing and for emulating it (the peripheral map
  follows the MG13, not a generic MG1x).

## The install code QR

The label carries a Zigbee 3.0 install code in QR form:

```
Z$A:<EUI64>$I:<16 random bytes>
```

The trailing two bytes of the QR string are a CRC-16/X-25 over the install code. Ours validates, and
ZHA accepts the string through `zha.permit` with `qr_code`.

**The install code is never used in practice.** The module joins with the default Trust Center link
key `ZigBeeAlliance09`, its Link Key Table is empty, and there is no per-device APS key. It is not
bound to a hub at the security layer. The only vendor binding is the `K32` gate
([03-gate.md](03-gate.md)).

## Lock header and test pads

The lock interface is a 2×4 dual-row pin header at 2.0 mm pitch; the pins are rectangular, roughly 0.5 × 0.25 mm and about 5 mm long. Six are the lock lines (all series 1 kΩ, all ESD-clamped). The five rear test pads `POGO1`–`POGO5` are separate bare pads at 2.54 mm pitch.

Header pins numbered from top-left in board position, rows left-to-right:

```
1 2 3 4
5 6 7 8
```

| pin | net | series R | SoC pin (QFN48) | role |
|---:|---|---|---|---|
| 1 | `+3.3V` | — | via `HGW3` to module rail | lock-side supply input; no direct continuity to the SoC |
| 2 | lock UART RX / wake | `R2` | PC11 (48) | lock serial receive / doorman-rx wake |
| 3 | spare | `R3` | PB14 (35) | not configured by vendor firmware |
| 4 | `WAKE_UP` in | `R4` | PB15 (36) | falling-edge wake input |
| 5 | lock UART TX | `R5` | PC8 (45) | lock serial transmit (19200 8N1) |
| 6 | spare | `R6` | PA4 (29) | not configured by vendor firmware |
| 7 | `ENABLE` out | `R7` | PF2 (3) | board-control output, high at boot |
| 8 | `GND` | — | exposed pad / VSS | common ground |

`PA0` (QFN48 pin 25) drives the LED chain via `R1`/`D1` and is not a lock-header signal.

| pad | net | what it is |
|---|---|---|
| `POGO1` | `N$1` / `VREGVDD` | **the module's 3.3 V supply rail**, directly connected to SoC `VREGVDD` (pin 39) and the `HGW3` output. Not a signal. Has a branch via `R1` to the onboard LED `D1`. |
| `POGO2` | PF0 (QFN48 pin 1) | module TX for the console UART (pad is labelled from the external side as RX); also **SWCLK** |
| `POGO3` | PF1 (QFN48 pin 2) | module RX for the console UART (labelled from the external side as TX); also **SWDIO** |
| `POGO4` | `N$6` / `RESETn` | **external reset, active-low**, wired directly to QFN48 pin 12. No continuity to any lock-header pin. |
| `POGO5` | — | ground / VSS |

Console is **115200 8N1**, no flow control, prompt `doorman>`. Fed from `POGO1` + `POGO5`, the module
runs standalone on the bench. When the module is seated, lock header pin 1 feeds the module rail
through `HGW3`; supplying header pin 1 + pin 8 keeps the lock-side ESD clamp rail live.

Warnings, both measured:

* Pulling `POGO1` low browns the module out. Tying it to the lock-side net can overvoltage the EFR32
  if that net is VBAT rather than 3.3 V.
* **Do not debug the serial link with a mains-powered UART attached.** A UART Pi is earthed; the lock
  and module float on batteries. Sharing ground, or paralleling a bench supply onto the lock-side rail,
  reliably kills the module↔lock link within minutes. With nothing attached, the same unit has stayed
  responsive past five hours. Use a battery-powered UART, or don't attach one.
* Don't probe `POGO4` with a multimeter while the module is running; the probe tip can briefly short
  `RESETn` to a neighbouring pad and reset the module. An earlier "active high" note came from exactly
  that kind of accidental short during probing.

### Power path and protection

`HGW3` is a 3-terminal inline supply device: GND, lock-header pin 1 input, and module rail (`POGO1` /
`VREGVDD`) output. It is a regulator or load switch; the exact part is not identified (the marking is
only `HGW3`). Diode-mode readings across the two non-ground pins were asymmetric (~0.48 V one way,
~1.6 V the other), which is consistent with a pass element/P-channel switch but not conclusive.

`U3` and `U4` are 4-channel ESD/transient-clamp arrays, top-marked `12A` with a rotated `F`, common GND
on pins 2 and 5. `U3` clamps lock-header pins 5, 6 and 7 plus the +3.3 V rail (pin 1); `U4` clamps
header pins 2, 3 and 4 (its fourth channel is spare/unused).

## Reset lines

`POGO4` is a clean external reset (active-low `RESETn`). The boot banner reports it:

```
Reset info: 0x03 (EXT)
Extended Reset info: 0x0301 (PIN)
```

What it clears and what survives:

| cleared (RAM) | survives (NV tokens) |
|---|---|
| `GATE_ENABLED` (the gate closes) | `K32` (token `0x27`) |
| network/RF state (it rejoins) | `doorman_key` (token `0x26`) |
| `print-rx-msgs`, `stay_awake` | `REBOOT_CTR` (token `0x28`) |
| `SERIAL_ACTIVATED` | the network key and TC link key |

A single reset preserves those tokens. Crossing the `REBOOT_CTR >= 5` factory-reset threshold also
leaves the Zigbee network and flushes token `0x26` (`doorman_key`); `K32` survives.

A low pulse on `POGO4` is **not** the same as the vendor's five-battery-cycle procedure, but repeated
external reset pulses count toward the same `REBOOT_CTR >= 5` factory-reset threshold. About five
resets leave the Zigbee network and put the module into network search; avoid rapid repeated resets
during bench work.

## The console

A Datek `custom` command group layered on top of EmberZNet's CLI. Every application command needs the
`custom` prefix; the bare name answers `No such command`.

Two behaviours to plan around: any received byte wakes the module for about two minutes, and the CLI
drops commands and answers `No such command` when it resets its state. Sleep 2–3 s between commands.

| command | effect |
|---|---|
| `custom get_enable_key` | prints token `0x27` (32 bytes, `K32`) |
| `custom set_enable_key <64 hex>` | writes token `0x27` |
| `custom set_enabled 0\|1` | writes `GATE_ENABLED` for this boot — **no key needed** |
| `custom ota_info` | prints gate state and the running firmware version |
| `custom get_key` / `set_key` / `random_key` | token `0x26` (`doorman_key`); `set_key` takes `{XX XX …}` (16 space-separated hex bytes in braces) |
| `custom dump_vars` | `enabled`, `activated`, `waiting_for_ack`, queue tail, sleep state |
| `custom netstat`, `info` | network state, parent, nwk |
| `custom dump_queue` | frames waiting for the lock |
| `custom dm_*` | lock-side queries and drivers (`dm_lock_status`, `dm_product_data`, `dm_get_user_code`, `dm_add_user_code`, `dm_rfm_reset`, …) |
| `custom crc <bytes>` | CRC oracle; reproduces **CRC-16/CCITT-FALSE** |
| `custom scramble` / `descramble` | the lock-link scramble, as an oracle |
| `custom encrypt` / `decrypt` | AES oracle |
| `custom send_serial`, `module_serial` | put a raw frame on the lock link |
| `custom stay_awake <seconds>` | extend the wake window |
| `keys print` | TC link key, network key, link-key tables. Treat as secrets. |
| `option print-rx-msgs` | print every received Zigbee frame |

`custom crc` table, useful for reproducing frames:

| input | output |
|---|---|
| `{0A 1B 2C}` | `0x313A` |
| `{00}` | `0xE1F0` |

That is poly `0x1021`, init `0xFFFF`, no reflection, xorout `0`. The serial link's CRC function is at
`0x264F6` in the firmware and its polynomial was never read out by hand; the console oracle plus
captured frames are what identify it as the same CRC `[inferred]`.

## SWD and debug access

The debug interface shares `PF0` and `PF1` with the console UART:

| signal | SoC pin | QFN48 | pad |
|---|---|---:|---|
| SWCLK | PF0 | 1 | `POGO2` |
| SWDIO | PF1 | 2 | `POGO3` |
| RESETn | pin 12 | 12 | `POGO4` |
| GND | VSS | 0 | `POGO5` |

The debug interface is not locked on this unit; flash and user-data were readable over SWD from a
Raspberry Pi using bit-banged `bcm2835gpio` (3.3 V logic, common ground). The running firmware reclaims
`PF0` as the console UART TX clock line, and OpenOCD cannot power up the debug port while reset is
held low — so the reliable sequence is: hold `POGO4`/`RESETn` low, start OpenOCD, release reset after
~60 ms. Console and SWD cannot be used simultaneously on these pins.

## Firmware build and version

Two different version numbers exist and they are not the same thing:

| what | value | source |
|---|---|---|
| Basic attribute `0x0001` (application version) | `31` on our unit | ZCL read |
| Basic `0x4000` (SW build id) | `3.1` | ZCL read |
| OTA `fileVersion` | `0x31006550` = `49.0.101.80` | OTA query, console `ota_info` |
| lock firmware / hardware / API (from the lock, via product data) | `2.1` / `0.1` / `2.0` | `0x1B` report |
| lock product code | `0x02` = `V2x` | `0x1B` report |

The FutureHome build, in the OTA image described in [09-ota.md](09-ota.md), reports Basic `0x0001` =
`21` in its own table. Ours runs
a newer build. Basic `0x0001` also selects a behaviour branch on the hub side: below `40` the hub clears
a slot with the legacy `0xEACC` `0x01`, at or above `40` with DoorLock `0x07`.

## What this all implies

* You can do all protocol work over Zigbee; the console is a convenience, not a requirement.
* You cannot change `K32` over Zigbee. Console, SWD, or the lock's serial `change enable key` are the
  only writers.
* A single module moves between networks freely. Re-pairing is a reseat.
* The module reboots when the lock power-cycles it. Every RAM flag, the gate included, comes back at
  default.
