# Korg Kaoss Pad KP3+ MIDI, SysEx & SD Card Specification

Verified against the Korg KP3+ Owner's Manual and KAOSS PAD KP3+ MIDI Implementation Revision 1.0 (2013.1).

## USB-MIDI Port Names (macOS CoreMIDI)

- **Input (from KP3+)**: `KP3+ - PAD`
- **Output (to KP3+)**: `KP3+ - SOUND`

## Program Recall (Bank Select + Program Change)

KP3+ contains **150 factory programs** (`000`–`149`, `FLt.1`–`Voc.5`). Because MIDI Program Change is 7-bit (`0–127`), programs `128–149` require Bank Select LSB = `1`:

| KP3+ Program Index | Display Code Range | `CC#0` (Bank MSB) | `CC#32` (Bank LSB) | Program Change (`PC`) |
| :--- | :--- | :---: | :---: | :---: |
| `000` – `127` | `FLt.1` – `CrS.3` | `0x00` (`0`) | `0x00` (`0`) | `0x00` – `0x7F` (`0` – `127`) |
| `128` – `149` | `CrS.4` – `Voc.5` | `0x00` (`0`) | `0x01` (`1`) | `0x00` – `0x15` (`0` – `21`) |

Always send `CC#0`, `CC#32`, and `PC` in that exact order on the KP3+ Global MIDI Channel (default Channel 1, `0xB0` / `0xC0`).

## Default Real-Time Control Change (CC) Map

*(Applies in normal performance mode outside `EXT.CTRL`; customizable via KP3+ Editor or Global MIDI Filter.)*

| CC # | Hex | Parameter | Range | Notes |
| :---: | :---: | :--- | :---: | :--- |
| `CC#12` | `0x0C` | Touch Pad X-Axis | `0–127` | Horizontal position (left to right) |
| `CC#13` | `0x0D` | Touch Pad Y-Axis | `0–127` | Vertical position (bottom to top) |
| `CC#92` | `0x5C` | Touch Pad On / Off | `0` = Off, `127` = On | Engages/releases pad touch remotely |
| `CC#93` | `0x5D` | Level Slider / Gate Time | `0–127` | Sample playback level / gate time |
| `CC#94` | `0x5E` | FX Depth Knob | `0–127` | Wet/dry depth; used for KP1/KP2 Y-Level remapping |
| `CC#95` | `0x5F` | Hold Button | `0` = Off, `127` = On | Freezes current X/Y coordinates |

### Sample Bank Trigger Notes (Default)
- **Sample Bank A**: MIDI Note `36` (`C2`)
- **Sample Bank B**: MIDI Note `37` (`C#2`)
- **Sample Bank C**: MIDI Note `38` (`D2`)
- **Sample Bank D**: MIDI Note `39` (`D#2`)

## System Exclusive (SysEx) Protocol

- **Header**: `F0 42 3g 00 01 1A`
  - `42`: Korg Manufacturer ID
  - `3g`: Global MIDI Channel (`g = 0x0..0xF` for channels 1–16)
  - `00 01 1A`: KP3+ Model ID
- **Key Function Codes**:
  - `0E`: Global Data Dump Request (`F0 42 3g 00 01 1A 0E F7`)
  - `1C 0p`: 1 Program Memory Data Dump Request (`p = 0x00..0x07` for Program Memory buttons 1–8)
  - `4C 0p <7-bit packed data>`: 1 Program Memory Data Dump (writes directly to Program Memory slot `p + 1`)
  - `4E <7-bit packed data>`: Sample Data Dump

## SD / SDHC Card File Specification

- **Media**: SD up to 2 GB or SDHC up to 32 GB (FAT16/FAT32), maximum **256 files** in root directory.
- **Audio Samples**: `00.wav`–`99.wav` (or `.aif`, `.p3s`, `.kps`) — **48 kHz, 8-bit or 16-bit Linear PCM**, stereo or mono, up to 16 beats (~13 seconds).
- **Program Memory Sets**: `0.p3p`–`9.p3p` (8 Program Memory buttons per file). *Note: original KP3 `.kpp` files are explicitly incompatible with KP3+.*
- **Global / All Data**: `0.p3g`–`9.p3g` (Global), `0.p3a`–`9.p3a` (All Data; `0.p3a` auto-loads on power-up).
