# 09 — OTA, and why we cannot update this unit

The module is the OTA **client**. It asks a coordinator for firmware; it never serves any. The image we
hold is FutureHome's, and it does not fit this unit for two independent reasons.

## Identity

Observed on air one second after the gate opened:

```
cluster 0x0019  frame control 0x01  cmd 0x01 (queryNextImageRequest)
  fieldControl      0x00
  manufacturerCode  0x101D      (ASSA ABLOY)
  imageType         0x0002
  fileVersion       0x31006550  = 49.0.101.80
```

The running version is also readable from the console: `custom ota_info` → `fw version = 822109520` =
`0x31006550`.

A second unit in the field runs `48.0.101.80` (`0x30006550`) and asks with the same manufacturer code and
image type (`0x101D` / `0x0002`) — so the mismatch described below applies to it too.

## The FutureHome image

`doorman_33.0.101.80.ota`, the build FutureHome distributes:

| ZCL OTA header field | value |
|---|---|
| file identifier | `0x0BEEF11E` |
| header version / length | `0x0100` / 56 |
| field control | 0 (no security credential) |
| manufacturerCode | **`0x1337`** (Datek product line) |
| imageType | `0x0002` |
| fileVersion | `0x21006550` = **33.0.101.80** |
| Zigbee stack version | `0x0002` |
| header string | `EBL doorman` |
| image size | 207742 bytes |

Payload is a Silicon Labs GBL record chain writing two ranges only:

| record | length | load address | covers |
|---|---|---|---|
| `0xFD0303FD` | `0xB0` | `0x000000` | `0x000000..0x0000AB` (app-info / vector block) |
| `0xFD0303FD` | `0x32A40` | `0x000200` | `0x000200..0x032C3B` (the application) |
| end | 4 | — | CRC32 `0x1150D8BC` |

## Why it is not a candidate

| conflict | module | image |
|---|---|---|
| manufacturer code | `0x101D` | `0x1337` |
| version | 49.0.101.80 | 33.0.101.80 |

A conforming OTA client rejects a response whose manufacturer code differs from its own. And even if it
ignored that, 33 < 49 is a downgrade, not an upgrade. Both would have to be wrong for this to work.

There is a third reason that predates either: **the gate covers OTA.** `imageNotify` is consumed in the
same pre-message hook, so while gated no update can even be offered. Twelve notify attempts produced
zero `queryNextImageRequest` frames.

## What the tokens mean for OTA

The GBL records never reach the SimEE/NVM3 token area. Therefore a firmware update — of this image or
any other build — **cannot** rewrite:

* token `0x27` `K32` (the Zigbee gate key),
* token `0x26` `DOORMAN_KEY` (the serial key),
* token `0x28` `REBOOT_CTR`.

So "flash a different brand's firmware to unlock the module" is not a path. The gate's input is data in
a token, and the token is outside the image. The same is true in reverse: an update cannot break a
working installation's binding.

## The brand question is settled

The manufacturer code is Datek's product-line code, shared by every Datek product including EVA-branded
meters. `imageType` is per product. Brand is not encoded in either, nor in any string in the image, nor
in any token. Both doorman device descriptors in the vendor hub key on `ASSA ABLOY` / `0x101D` for every
reseller. There is nothing on the module to select a brand.

The remaining open question is only which `(manufacturerCode, imageType)` pair the client will *accept*
in a response. The client queries with `0x101D`; whether it also accepts `0x1337` is
`[open]` — one post-gate notify per code would settle it.

## How a vendor hub serves it

FutureHome's hub does not compare manufacturer codes at all. `nextImageRqHandler` answers out of a
registry built from the `.ota` headers in its storage; the only hardcoded manufacturer code in it is the
hub's own `0x133D` for its own hardware. It also never sends a payloadType-3 notify, and it does not
answer or require ZDO `Match_Desc`.

So on a FutureHome hub, a module whose notify it answers would get FutureHome's image served. Whether
the module then accepts or rejects that image at the client layer is untested for a FutureHome-built
module. Our EVA unit asks for `0x101D` and would, by spec, reject `0x1337`.

## Where an update would have to come from

* **EVA / Datek cloud.** EVA's app triggers updates through an authenticated cloud API
  (`/homes/{id}/devices/{deviceId}/updateSoftware`) and never exposes a URL. Getting the image needs an
  EVA account with a matching device, or the vendor.
* **Homely.** Same shape, different tenant.
* **A `49.x` or later build with `0x101D`.** That is the object we want. Nothing public serves it.

An upgrade is therefore blocked on vendor material, not on protocol work. If you obtain an image, check
its `(manufacturerCode, imageType, fileVersion)` in the 56-byte header before anything else, and verify
that the `fileVersion` is greater than the unit's running version.

## Integration caveat

Neither ZHA nor z2m will show an installed firmware version for this device from Basic attributes. ZHA's
update entity derives `installed_version` from the OTA cluster's `current_file_version`, which is a
*server* attribute, and this module is the client. Expose the SW build id and the running
`fileVersion` as separate diagnostic entities instead.
