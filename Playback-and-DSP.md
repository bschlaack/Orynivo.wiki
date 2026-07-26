# Playback and DSP

## Gapless playback

Sequential PCM queues reuse one output session. The following FFmpeg decoder is
prefetched and appended without reopening the audio device. Shuffle and native
DSD use track-by-track handling.

## ReplayGain

ReplayGain can be disabled or set to track or album mode with fallback to the
other available value. Embedded tags are imported during scanning. Analysis of
missing values is optional because it can be expensive on large libraries.

## Parametric equalizer

Orynivo supports:

- peak filters
- low/high shelves
- low/high pass filters
- preamp
- Equalizer APO and AutoEQ imports
- GraphicEQ curves

Profile changes crossfade briefly to avoid clicks. Filter processing occurs
after ReplayGain and before PCM output.

## Other controls

- Optional +6 dB PCM output boost
- Optional crossfade for non-gapless queue transitions
- Seeking for local and remote tracks
- Synchronized and plain lyrics
- Cached transport waveform
- Windows System Media Transport Controls
