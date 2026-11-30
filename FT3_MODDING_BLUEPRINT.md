# Panasonic Lumix DMC-FT3 / DMC-TS3 - Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-FT3 / DMC-TS3
- **SoC / CPU**: Venus Engine FHD (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: uITRON
- **Firmware**: `FT3__V12.bin` (v1.20, `23232000` bytes / `0x1627e00`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `d42e650726ce4ddf3be0d8b2dc7d06bb` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `ce6ec28750550ecfce79dcead7744d2c6353ab0c10787a5d744d0af3faf2b65f`
- **SDRAM Load Address (VMA)**: `0x7b700000`
- **Ghidra 12.2 C Decompilation**: **16 774 functions** (**99.85% clean**, 684 352 lines, 16.32 MB) in `decompiled/ft3_program_all.c`

---

## 2. Partition Table (17 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x7800` (30 KB) | `0x00000000` |
| `01` | `program` | `0x7e00` | `0x658000` (6496 KB) | `0x00080000` |
| `02` | `storage` | `0x65fe00` | `0x0` (0 KB) | `0x00880000` |
| `03` | `eep_ow_a` | `0x65fe00` | `0x2000` (8 KB) | `0x00880000` |
| `04` | `eep_ow_b` | `0x661e00` | `0x2000` (8 KB) | `0x008a0000` |
| `05` | `eep_adj` | `0x663e00` | `0x3000` (12 KB) | `0x008c0000` |
| `06` | `eep_fix` | `0x666e00` | `0x5000` (20 KB) | `0x008c3000` |
| `07` | `history` | `0x66be00` | `0x20000` (128 KB) | `0x008e0000` |
| `08` | `opedata` | `0x68be00` | `0x28000` (160 KB) | `0x00900000` |
| `09` | `osdover` | `0x6b3e00` | `0x3c0000` (3840 KB) | `0x00940000` |
| `10` | `osddata` | `0xa73e00` | `0x1c0000` (1792 KB) | `0x00d00000` |
| `11` | `packfile` | `0xc33e00` | `0x580000` (5632 KB) | `0x00f60000` |
| `12` | `ninsho_fc1` | `0x11b3e00` | `0x4000` (16 KB) | `0x01680000` |
| `13` | `ninsho_fc2` | `0x11b7e00` | `0x1c000` (112 KB) | `0x016a0000` |
| `14` | `web_uploade` | `0x11d3e00` | `0x400000` (4096 KB) | `0x016e0000` |
| `15` | `frame_pack` | `0x15d3e00` | `0x50000` (320 KB) | `0x02ae0000` |
| `16` | `avchd_info` | `0x1623e00` | `0x4000` (16 KB) | `0x02b40000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: FT3 v1.20 ===
Partitions: 17
Program VMA (detected): 0x7b700000
Free Code Cave (0xFF) : 0x650918..0x657fff (29.7 KB)
  DMC-          -> 0xff10:"DMC-FT3"
  .upd          -> 0x54c6cb:"A:\\FT3e.upd", 0x54c6d6:"A:\\FT3.upd"
  .AHX          -> 0x54c650:"\\FT3.AHX", 0x54c65a:"\\FT3E.AHX"
  FIRMWARE.BIN  -> 0x50ae45:"B:\\FIRMWARE.BIN", 0x50ae55:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x50ae27:"{B:\\ROMDATA.BIN", 0x50ae36:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x4f133f:"{B:\\SETUP.ADJ", 0x4f134d:"A:\\SETUP.ADJ"
  .RW2          -> 0x511b78:".RW2", 0x54c790:".RW2"
  .RAW          -> 0x511b7e:".RAW", 0x54c78a:".RAW"
  AVCHD         -> 0x4d4f09:"Lumix.AVCHD.DSC.", 0x4d5114:"|{AVCHD_ROOT", 0x4d57f9:"{\\PRIVATE\\AVCHD"
OSD Magic / Battery   : 0x204c4446 / lockout @ not found
```
