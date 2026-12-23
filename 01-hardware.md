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
| radio | bare Silicon Labs **EFR32MG13P** (Series 1) on a Datek shielded daughterboard (`Radio`/`Datek`/`2017`) |
| reference crystal | 38.4 MHz, discrete |
| Zigbee stack | EmberZNet 6.5.5 GA, build 432 |
| device type | sleepy end device |
| power | from the lock's battery compartment |

Two negative results worth keeping:

* The **model identifier is a compile-time string** in the module firmware, the same on every unit of
  that build, whatever brand sold it. There is no partner or brand field on the module. Brand lives in
  the cloud app and the sales channel, not in the device.
* The **part number is EFR32MG13P** (512 KB flash, 64 KB RAM), established by running the firmware
  image in Renode and seeing which flash, RAM and peripheral addresses it actually touches. The
  discrete 38.4 MHz crystal already ruled out MG24 (39 MHz) and an integrated Silicon Labs module
  part (those carry their own crystal), leaving an MG1x. The part matters for SWD flashing and for
  emulating it (the peripheral map follows the MG13, not a generic MG1x).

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

## The pogo pads

Eight spring-loaded contacts, 4×2. Six are the lock lines (all series 1 kΩ, all ESD-clamped).

| pad | net | what it is |
|---|---|---|
| `POGO1` | `N$1` | **the module's 3.3 V supply rail.** Not a signal. |
| `POGO2` | `N$4` | module RX (console) |
| `POGO3` | `N$5` | module TX (console) |
| `POGO4` | `N$6` | **external reset, active high** |
| `POGO5` | — | ground |

Console is **115200 8N1**, no flow control, prompt `doorman>`. Fed from `POGO1` + `POGO5`, the module
runs standalone on the bench.

Warnings, both measured:

* Pulling `POGO1` low browns the module out. Tying it to the lock-side net can overvoltage the EFR32
  if that net is VBAT rather than 3.3 V.
* **Do not debug the serial link with a mains-powered UART attached.** A UART Pi is earthed; the lock
  and module float on batteries. Sharing ground, or paralleling a bench supply onto the lock-side rail,
  reliably kills the module↔lock link within minutes. With nothing attached, the same unit has stayed
  responsive past five hours. Use a battery-powered UART, or don't attach one.

## Reset lines

`POGO4` is a clean external reset. The boot banner reports it:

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

A `POGO4` pulse is **not** the same as the vendor's five-battery-cycle pairing trigger, and it does not
count toward that path. It is the right trigger for repeatable bench work.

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
| `custom get_key` / `set_key` / `random_key` | token `0x26` (`doorman_key`) |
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
