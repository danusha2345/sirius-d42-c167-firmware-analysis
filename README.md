# Siemens/Continental Sirius D42 C167 Firmware Dump

Static reverse-engineering notes for an old Chevrolet ECU firmware image.

## Files

- `proshivka.bin` - raw 512 KiB flash dump.
- `FIRMWARE_ANALYSIS.md` - static firmware map and current reverse-engineering notes.
- `checksums.txt` - file size and SHA256 checksum.

## Firmware Identity

- Size: `524288` bytes (`0x80000`)
- SHA256: `ec9a74211bc191bef53386020f15a43b8a5927d690c39309e48179027fcd1e2e`
- MCU family used for analysis: Infineon C167CS / C166.
- ECU family identified from strings and public part cross-references:
  Siemens/Continental Sirius D42, Chevrolet Aveo/Kalos 1.2 area.
- Local identifiers in the dump include:
  - `5WY1E57G--01173461066   07125012203957KR77147611D0`
  - `D10900.DAT`

## Current State

This is static analysis only. Function and table names are conservative:
confirmed items are tied to direct code/register evidence, while map names are
left as candidates until lookup/interpolation code or matching A2L/DAMOS data is
recovered.

No license is granted here for third-party firmware content. Use the material
only where you have the legal right to do so.
