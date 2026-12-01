# fujifilm-xf1-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm XF1** (`FPUPDATE.DAT`, v1.01).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **XF1** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v1.01, 27.36 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `776c992ad4ead288d3fe25db8e8bbb59349a74044e75b976a82b9ec5ad653a9b` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0xcc25c.bin` | `0xcc25c` | 32-bit | `0x5a4400` | `0x632620` | 1 | `decompiled/stream_00_0xcc25c.c.gz` |
| `stream_01_0x1c825c.bin` | `0x1c825c` | 32-bit | `0xcfbe00` | `0xe63210` | 1 | `decompiled/stream_01_0x1c825c.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
