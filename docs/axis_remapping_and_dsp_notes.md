# Critical DSP Differences & Axis Remapping Engineering Notes

Cross-auditing all 60 KP1 and 100 KP2 factory presets against pages 119–121 of the Korg KP3+ Owner's Manual exposed five structural hardware differences that a host controller **must** compensate for to achieve maximum fidelity.

## 1. The Sampler Y-Axis "HPF Trap" (11 Presets Affected)

- **KP1 (`51–53`, `57–58`) & KP2 (`90–92`, `94`, `99`)**: Touch Pad **Y-Axis = FX Level / Playback Level**.
- **KP3+ (`SMP.1`–`SMP.4`, `SMP.6`)**: Touch Pad **Y-Axis = HPF Cutoff & Resonance** (Default FX Release = `90`).
- **Impact**: If a controller passes KP1/KP2 Y coordinates directly to KP3+ `CC#13`, pushing up for louder playback high-passes away all low frequencies.
- **Fix in Bank JSON**: `route_source_y_to_fx_depth_cc94: true` and `clamp_kp3p_pad_y: 0`. The host controller routes incoming Y to `CC#94` (FX Depth) or `CC#93` (Level Slider) while holding `CC#13 = 0` so the HPF stays completely open.

## 2. Filter + Delay & Filter + Reverb X/Y Axis Inversion (8 Presets Affected)

- **KP1 (`28`, `37`, `38`) & KP2 (`27`, `28`, `34`, `37`, `38`)**: **X = Filter Cutoff / Vowel**, **Y = Delay or Reverb Level**.
- **KP3+ (`FLt.6`–`FLt.8` Filter+Delay, `FLt.9`–`FL.11` Filter+Reverb)**: **X = Delay Time / Reverb Depth**, **Y = Filter Cutoff & Resonance**.
- **Fix in Bank JSON**: `swap_xy: true`.
  - On `FLt.9 LPF&Reverb` and `FL.11 BPF+&Reverb`, swapping X/Y achieves a **1:1 exact parameter match** (KP1/KP2 X→Filter Cutoff, Y→Reverb Depth).
  - On `FLt.6 LPF&Delay` and `FLt.8 BPF+&Delay`, swapping X/Y maps Filter Cutoff to KP3+ Y while `route_source_y_to_fx_depth_cc94: true` controls Delay Depth via `CC#94` (and KP3+ X sets Delay Time).

## 3. Manual vs. LFO Flanger (`KP2 #10`) & Voice OSC (`KP2 #82`)

- **KP2 `#10 Flanger`** has `X = Delay Time`, `Y = Resonance, Reverb` — a **manual** comb/flanger, not an LFO flanger. Mapping it to KP3+ `Mod.3 JET+` (`X = Delay Time`, `Y = Feedback`) restores exact manual comb-sweeping (with `LF.10 Flanger` listed as an alternative for LFO sweeps).
- **KP2 `#82 Voice OSC`** has `X = Pitch`, `Y = Formant`. KP3+ `Syn.4 LoFi Synth (Lofi Talk)` natively implements `X = Synth Pitch`, `Y = 1st & 2nd Formant` — a direct 1:1 DSP match without needing a sample workaround.

## 4. Pitch Shifter Trade-Offs (`KP1 #18`, `KP2 #14`, `#19`, `#43`)

KP3+ offers three pitch shifters with distinct Y-axis behavior:
- `Md.16 PitchShift`: Full-band pitch on X, **HPF Cutoff & Resonance** on Y (clamp `Y = 0` for full-band dry pitch).
- `Md.17 MidPitch`: Mid-band pitch on X, **Mix Balance** on Y.
- `Md.18 Pitch&Dly`: Pitch on X, **Delay Depth** on Y (ideal for KP2 `#14 Pitch Shifter` which had `Y = Reverb`).
- KP3+ cannot run independent L/R dual pitch shifters (`KP1 #18`, `KP2 #43`) or hardware-quantized scale intervals (`KP2 #19`); for `#19`, the host controller can quantize `CC#12` to discrete semitone values.

## 5. Missing KP2 Internal Synth & SFX Generators (15 Presets)

KP2 included 17 internal synth/SFX algorithms (`66–82`). KP3+ directly covers `#79 Siren` (`Syn.6 Siren`) and `#82 Voice OSC` (`Syn.4 LoFi Synth`), leaving **15 KP2 synth/SFX presets** (`66–78`, `80–81`) without identical internal oscillators. For these 15 presets, this library provides:
- The closest native KP3+ `Syn.*` program for immediate zero-sample playability, **and**
- Synthesized **48 kHz 16-bit stereo PCM WAV** files (`samples/kp2_synths_48k16b/00.wav`–`15.wav`) formatted natively for KP3+ SD cards / Sample Banks A–D.
