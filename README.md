# KP1 & KP2 Preset Library for Korg Kaoss Pad KP3+

Authoritative preset archive, DSP recreation specification, and controller-ready conversion banks for running the complete **Korg Kaoss Pad 1 (KP1, 60 programs)** and **Korg Kaoss Pad 2 (KP2, 100 programs)** libraries on **Korg Kaoss Pad KP3+ (150 programs)** hardware.

This repository is a **pure research and data library** designed to be consumed directly by host-side KP3+ controller software (where the host manages virtual `KP1 Bank` and `KP2 Bank` libraries and drives KP3+ over USB-MIDI/DIN-MIDI as a real-time DSP engine, saving to KP3+ hardware User Program Memory `1–8` only when desired).

## Hardware Reality & DSP Boundaries

- **KP3+ (2013)** runs **150 fixed DSP ROM algorithms** (`FLt.1`–`Voc.5`, indices `0–149`). Unlike the Kaoss Pad V (2026), KP3+ does **not** allow loading custom DSP bytecode or building new signal chains on the DSP.
- Therefore, maximum-fidelity KP1/KP2 recreation on KP3+ is achieved through four deterministic layers:
  1. **Exact DSP Program Selection** across all 150 KP3+ ROM programs (verified verbatim against Korg KP3+ Owner's Manual pp. 119–121).
  2. **Host-Side X/Y Axis Remapping** (`swap_xy`, `invert_x`, `route_source_y_to_fx_depth_cc94`, `clamp_kp3p_pad_y`) — critical because KP3+ swapped X/Y axes on Filter+Delay/Reverb combos and replaced Sampler Y-axis Level with **HPF Cutoff & Resonance**.
  3. **Real-Time MIDI CC & Gain Staging** (`CC#94 FX Depth`, `CC#93 Level Slider`, `CC#95 Hold`, and analog input drive where KP1/KP2 stacked Distortion before Filter/Delay/Reverb).
  4. **48 kHz 16-bit PCM Sample Fallback** (`samples/kp2_synths_48k16b/00.wav`–`15.wav`) for the 15 KP2 internal synth/SFX oscillators (`66–78`, `80–81`) that have no direct KP3+ ROM synth equivalent (note: KP2 `#82 Voice OSC` is natively matched by KP3+ `Syn.4 LoFi Synth`).

## Fidelity Breakdown (160 Total Legacy Presets)

| Source Bank | Total | Exact (`95`) | Close (`80`) | Approx (`62`) | Sample-Assisted (`72`) | X/Y Axis Swaps | Y→CC#94 Remaps (HPF Trap) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **KP1 (1999)** | 60 | 29 | 24 | 7 | 0 | 7 | 8 |
| **KP2 (2002)** | 100 | 59 | 21 | 5 | 15 | 11 | 6 |
| **Combined** | 160 | 88 | 45 | 12 | 15 | 18 | 14 |

## Repository Structure

```text
├── README.md
├── LICENSE
├── data/
│   ├── kp1_factory_60.json            # Verbatim 60 KP1 programs (names, groups, X/Y, comments)
│   ├── kp2_factory_100.json           # Verbatim 100 KP2 programs (names, groups, X/Y)
│   └── kp3plus_factory_150.json       # Verbatim 150 KP3+ programs (manual pp. 119-121: X/Y, FX Release, BPM, MIDI)
├── banks/
│   ├── kp1_bank_for_kp3plus.json      # Controller-ready KP1 Bank (MIDI recall + axis_transform + dsp_setup)
│   ├── kp2_bank_for_kp3plus.json      # Controller-ready KP2 Bank (MIDI recall + axis_transform + dsp_setup + samples)
│   └── kp1_kp2_to_kp3plus_mapping.csv # Flat 160-row reference table
├── docs/
│   ├── kp3plus_midi_sysex_spec.md     # Verified KP3+ MIDI Bank Select/PC, CC map, SysEx F0 42 3g 00 01 1A, SD spec
│   ├── axis_remapping_and_dsp_notes.md# Critical DSP differences, axis swaps, and Sampler HPF trap analysis
│   ├── kp1_recreation_guide.md        # Complete 60-preset KP1 -> KP3+ recreation reference
│   └── kp2_recreation_guide.md        # Complete 100-preset KP2 -> KP3+ recreation reference
└── samples/
    └── kp2_synths_48k16b/             # 16 synthesized 48kHz 16-bit stereo WAVs (00.wav-15.wav) + manifest.json
```

## Controller Integration Contract

When a host controller loads an entry from `banks/kp1_bank_for_kp3plus.json` or `banks/kp2_bank_for_kp3plus.json`:

1. **Recall KP3+ Program**: Send `CC#0 = midi_recall.bank_msb` (`0`), `CC#32 = midi_recall.bank_lsb` (`0` for `0–127`, `1` for `128–149`), then `Program Change = midi_recall.program_change`.
2. **Initialize DSP State**: Send `CC#94 = dsp_setup.fx_depth_cc94`. If `axis_transform.clamp_kp3p_pad_y` is non-null (e.g., `0` on Sampler/Pitch programs), send `CC#13 = 0`.
3. **Transform Live Pad Input `(src_x, src_y)` in `0..127`**:
   - If `axis_transform.swap_xy`: swap `(src_x, src_y)`.
   - If `axis_transform.invert_x`: `x = 127 - x`; if `axis_transform.invert_y`: `y = 127 - y`.
   - If `axis_transform.route_source_y_to_fx_depth_cc94`: send original `src_y` to `CC#94 (FX Depth)` instead of `CC#13`, and keep `CC#13` clamped to `clamp_kp3p_pad_y`.
4. **Optional User Slot Persistence**: Only when the user explicitly saves a preset to KP3+ hardware Program Memory (`1–8`), transmit the KP3+ 1-Program SysEx dump (`F0 42 3g 00 01 1A 4C 0p ... F7`).

## Official Sources

- Korg KP1 Owner's Manual (60 Programs): `https://cdn.korg.com/us/support/download/files/fd2645eec4f900367d527ada23948924.pdf`
- Korg KP2 MIDI Implementation & Effect Program List (100 Programs): `https://cdn.korg.com/us/support/download/files/25177b0a94d413179eb79fc6a76d8406.pdf`
- Korg KP3+ Owner's Manual (150 Programs, pp. 119–121): `https://cdn.korg.com/jp/support/download/files/8b53ee1ad932e87be13b8b989545c3e3.pdf`
- Korg KP3+ Official Product Specifications: `https://www.korg.com/us/products/dj/kaoss_pad_kp3_plus/page_2.php`
- Korg KP3+ MIDI Implementation Revision 1.0 (2013.1)
