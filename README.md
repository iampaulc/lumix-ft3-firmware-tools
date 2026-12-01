# Panasonic Lumix DMC-FT3 / DMC-TS3 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (16 774 functions / 684 352 lines of C)** for the **Panasonic Lumix DMC-FT3 / DMC-TS3** (Venus Engine FHD (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `d42e650726ce4ddf3be0d8b2dc7d06bb`.
  - Roundtrip verified: `SHA-256 = ce6ec28750550ecfce79dcead7744d2c6353ab0c10787a5d744d0af3faf2b65f`.
- **Full C Decompilation Included (`decompiled/ft3_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x7b700000`** (`mn10300:LE:32:default`).
  - **16 774 functions** decompiled (**99.85% clean**, **684 352 lines of C**, ~16.32 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 17 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/ft3_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x7b700000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 17 extracted partitions + `partitions.json` |
| `FT3__V12.bin` / `FT3__V12_DECRYPTED.bin` | Official & decrypted v1.20 firmware images |
| `FT3_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info FT3__V12.bin
node lumix_fw_tool.mjs decrypt FT3__V12.bin FT3__V12_DECRYPTED.bin
node lumix_fw_tool.mjs scan FT3__V12_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FT3__V12_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack FT3__V12_DECRYPTED.bin decrypted_partitions FT3_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FT3_MOD_DEC.bin FT3_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin ft3_program.elf auto
```
