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

## If we build our own image — acceptance criteria

The vendor image fails on fields we control. A custom image is accepted when these hold:

| # | requirement | whose | notes |
|---|---|---|---|
| 1 | gate open for the whole exchange | us | `0x0019` is behind the gate like everything else; the module sends its own `queryNextImageRequest` ~1 s after the gate opens |
| 2 | ZCL OTA header: `manufacturerCode 0x101D`, `imageType 0x0002`, `fileVersion` **greater** than the running version | us | bump the major byte: `0x32006550` = 50.0.101.80. `<=` current is a downgrade and rejected by the client |
| 3 | field control `0x0000` | us | no security-credential field, no min/max hardware-version constraints — same as the vendor image, so the client checks neither |
| 4 | payload = 6-byte prefix (`u16 0`, `u32 len`) + GBL tag chain | us | header tag `0x03A617EB` (len 8, spec version `0x03000000`, **type word 0 = not encrypted, not signed**), application tag `0xF40A0AF4`, `0xFD0303FD` program records (`0x0`: 0xAC-byte app-info block, `0x200`: application), end tag `0xFC0404FC` with CRC32 (zlib) over magic..end-tag header. `work/extract.py` walks and rebuilds the chain; `commander gbl create` emits the same |
| 5 | no signature required by the bootloader | **not ours** | the vendor's own GBL is unsigned and unencrypted: header type word `0x00000000`, no `0xF70A0AF7` signature tag, no encryption tags. The 33.x app has no ECDSA/signature code either — it streams the image through `ota-storage-eeprom` / `bootloader-interface-app.c` and leaves the check to the bootloader. Their fleet accepts unsigned images, so that build line has secure boot off. Whether our 49.x bootloader agrees is `[open]` — no bootloader dump exists; one SWD read or a first attempt settles it |
| 6 | one version value everywhere | us | see below |

**The version is in the image, four times.** In the 33.x image the u32 app version `0x21006550` sits at
`0x58` (bootloader app-info block at the start of the app slot) and in three OTA-client constants of the
app (`0x25b00`, `0x2ae60`, `0x2c55c`), plus the GBL application tag and the ZCL header `fileVersion`.
Set all of them to the same value above the running one, or the module keeps reporting the old version
after flashing (and keeps being offered an update). The value the client quotes in its query is one of
these.

**What an OTA cannot touch.** The program records write `0x000000..0x0000AC` and `0x000200..0x032C3C`
only. The token area (`K32` `0x27`, `DOORMAN_KEY` `0x26`, `REBOOT_CTR` `0x28`) lies outside, so the gate
key, the module↔lock serial key and the boot counter survive any OTA. A custom app that wants a working
install to keep working has to keep that NV layout, and the app slot has room for about the vendor's
203 KB — a bigger image does not fit. The bootloader is not updatable this way (no `0xF50909F5` tag).

**Cheapest end-to-end proof before trusting custom code:** re-wrap the 33.x GBL — patch the four
version constants and the GBL application tag to e.g. `0x32006550`, emit a new 56-byte ZCL header with
`0x101D` / `0x0002` / `0x32006550`, recompute the CRC32, and serve it. If the client accepts and the
bootloader installs it, the whole path is proven on the one image whose behaviour we have emulated; the
app itself is older code, so that is a stepping stone, not a destination.

**Serving:** the module is the client and polls on its own. Anything that answers
`queryNextImageResponse` and `imageBlockRequest` works — the harness's `0x0019` ops (`cmdRsp` in
`probe/doorman_probe.mjs`), a local zigbee-ota index, or ZHA's OTA provider (which already answers the
query, today with `NO_IMAGE_AVAILABLE`). `imageNotify` is not needed and is dropped while gated. Expect
a slow transfer: sleepy end device, poll-driven.

## Integration caveat

Neither ZHA nor z2m will show an installed firmware version for this device from Basic attributes. ZHA's
update entity derives `installed_version` from the OTA cluster's `current_file_version`, which is a
*server* attribute, and this module is the client. Expose the SW build id and the running
`fileVersion` as separate diagnostic entities instead.
