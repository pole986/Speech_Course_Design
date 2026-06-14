# Voice-Preserving Slow Playback Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace `FX:4` sample duplication with a fixed-point, voice-oriented two-times time stretcher.

**Architecture:** Keep the existing half-size SD read for `AUDIO_FX_SLOW`.
Add bounded pitch-lag matching and crossfaded waveform continuation inside
`audio_app.c`, with slow-effect state reset through the existing effect reset
path. No other effect or hardware path changes.

**Tech Stack:** STM32F407, ARMCC 5, C, FatFs, I2S DMA, Python unittest.

---

### Task 1: Lock The Slow-Effect Contract

**Files:**
- Modify: `tests/test_playback_effect_modes.py`

- [x] Add a test requiring fixed slow-input sizing, a human-voice pitch search
  range, waveform-difference matching, crossfade, and slow-state reset.
- [x] Add a regression assertion rejecting `output[i] = samples[i / 2U]`.
- [x] Run `python -m unittest tests.test_playback_effect_modes -v`.
- [x] Confirm the new test fails because the WSOLA helpers are absent.

### Task 2: Implement The Fixed-Point Voice Stretcher

**Files:**
- Modify: `Core/Src/audio_app.c`

- [x] Define bounded slow-input, pitch-lag, comparison-window, and crossfade
  constants.
- [x] Add slow-playback state and clear it in `reset_effect_state()`.
- [x] Implement absolute waveform-difference scoring using integer arithmetic.
- [x] Select the best pitch lag from the human-voice range.
- [x] Replace sample repetition with original-block output followed by
  pitch-aligned continuation and a linear transition crossfade.
- [x] Run `python -m unittest tests.test_playback_effect_modes -v` and confirm
  the targeted tests pass.

### Task 3: Regression And Firmware Verification

**Files:**
- Existing source and tests only.

- [x] Run `python -m unittest discover -s tests -v`.
- [x] Rebuild `MDK-ARM/Audio_Record_Play.uvprojx` with the installed Keil
  command-line tool.
- [x] Confirm the build log reports zero errors and zero warnings.
- [x] Review `git diff -- Core/Src/audio_app.c tests/test_playback_effect_modes.py`
  to confirm no unrelated function changed.
