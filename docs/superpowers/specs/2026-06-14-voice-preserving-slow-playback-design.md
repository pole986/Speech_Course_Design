# Voice-Preserving Slow Playback Design

## Goal

Replace the current `FX:4` sample repetition with a lightweight, real-time,
voice-oriented time-stretch effect. Playback duration remains approximately
two times the source duration while vocal pitch and timbre remain substantially
closer to the original recording.

## Scope

- Modify only the `AUDIO_FX_SLOW` playback path in `Core/Src/audio_app.c`.
- Keep the 16 kHz sample rate and the existing I2S DMA buffer sizes.
- Do not change recording, normal playback, pitch, echo, mix, filter, OLED,
  codec, SD card, or button behavior.
- Use fixed-point integer arithmetic only.

## Algorithm

The slow path continues reading 256 source samples for every 512 output
samples, preserving the existing two-times duration ratio.

For voiced speech, the processor searches a bounded human-pitch lag range in
the newest source block. It selects the lag with the lowest waveform
difference, then extends the block by reusing pitch-aligned waveform periods.
A short linear crossfade is applied where the original block transitions into
the synthesized continuation.

For silence or weakly periodic speech, the processor falls back to a stable
block continuation rather than applying an unreliable pitch estimate.

State consists only of the previous slow-playback input block and validity
flags. It is cleared by the existing `reset_effect_state()` call when playback
starts or the effect mode changes.

## Resource Limits

- Input block: 256 samples.
- Output block: 512 samples.
- Pitch search: approximately 80-400 Hz at 16 kHz.
- Comparison window and crossfade are bounded constants.
- No FFT, floating point, dynamic allocation, or additional files.

## Verification

- Static regression tests confirm the old `samples[i / 2U]` implementation is
  removed and that pitch search, waveform difference, crossfade, and state
  reset are present.
- The complete existing Python test suite must remain green.
- Keil must rebuild the firmware with zero errors and zero warnings.
- Board verification compares `FX:0` and `FX:4` using the same recorded voice:
  duration should be close to two times, while perceived pitch should remain
  close to the original.
