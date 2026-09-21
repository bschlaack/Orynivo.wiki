# Playback and DSP

## Gapless playback

Sequential PCM queues reuse one output session. The following FFmpeg decoder is
prefetched and appended without reopening the audio device. Shuffle and native
DSD use track-by-track handling.

## ReplayGain

ReplayGain can be disabled or set to track or album mode with fallback to the
other available value. Embedded tags are imported during scanning. Analysis of
missing values is optional because it can be expensive on large libraries.

## Visualizer

**Visualisierung** in the sidebar opens a fullscreen music visualizer that reacts to the
playing audio. Escape closes it, a click or Space switches the preset, the arrow keys step
through them, and R resets the picture. With **Reduce motion** enabled it draws a static
spectrum instead of animating.

Presets are INI-style text with `per_frame_init`, `per_frame`, and `per_pixel` expression
blocks plus `decay`, `zoom`, `warp`, `blur_level`, `wave_alpha`, and `wave_scale`. A
`per_point` block moves every waveform point, and `shape_N_*` keys add regular polygons with
their own `per_frame` and `per_point` programs. Supported
expressions are arithmetic, comparisons, logical operators, the ternary operator, `if(...)`,
the usual math functions, `pi`, `rand(n)`, the compound assignments `+=`, `-=`, `*=`, `/=`,
and `%=`, `loop(count, statements)`, the shared `megabuf`/`gmegabuf` tables, and `//`
comments. Milkdrop's `warp_N`/`comp_N` HLSL shader blocks run when they parse; the per-pixel
comp pass draws on a reduced-resolution grid and is left out for the rest of the frame when it
would exceed the frame budget. Unknown keys are ignored, so
Milkdrop presets degrade instead of failing. Put your own `.oryvis` or `.milk` files into the
folder configured under **Preset folder** (default: a `visualizer-presets` folder below the
per-user data directory); files that cannot be parsed are skipped and counted in the on-screen
label.

## Output sample rate

**Maximum output sample rate** under Playback caps the PCM output rate for exclusive
WASAPI and ASIO/cwASIO. **Automatic** (the default) uses the highest rate the device
offers, which is right for most setups; a cap helps when a driver advertises a rate it
cannot reproduce cleanly, such as a Sound BlasterX AE-5 in Direct Mode reporting
384 kHz. A cap only reorders the candidates, so playback still falls back to a higher
rate when the device supports nothing at or below it.

DSD sources are unaffected by this setting in one respect: they are always converted at
an exact division of their own rate (176.4 kHz or 88.2 kHz for DSD64, and so on), never
at a fractional ratio.

## Audio analysis

Optional acoustic analysis derives compact descriptors for every track: energy,
brightness, dynamics, and the estimated musical key as a Camelot wheel label.
It decodes at most 90 seconds per track through FFmpeg with one worker thread at
reduced priority, stores only the resulting numbers in the library database, and
never modifies your audio files. Sources that cannot be decoded are retried no
sooner than seven days later.

The descriptors power the metadata-based mixes and the harmonic ordering
described in **Genre Cloud and Infinite Mix**. Orynivo fills missing values
automatically in small background batches while playback is active, for local
tracks and every reachable Orynivo Server. To analyze the complete library at
once, open **Settings > Playback** and select **Analyze audio features**. The
action explains itself in the section, reports progress, is cancelled by leaving
Settings, and requests bounded batches from each configured Orynivo Server.

The estimated key appears as the optional **Key** column in the track tables and
in **Show track information**. Tonally flat or ambiguous audio intentionally
receives no key.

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

## Lyrics and karaoke

The transport's note button replaces the main content with the lyrics view. It
prefers cached synchronized lyrics, then downloaded or embedded plain lyrics, and
highlights the active synchronized line while following the audible playback
position.

**Karaoke** in that view opens a fullscreen window: the active line is centered
and emphasized while neighbouring lines fade out, over the current cover as a
dimmed backdrop. Enhanced LRC lyrics with word timestamps highlight the active
word and keep already-sung words in the accent colour. Leave it with Esc or a
click. Karaoke needs synchronized lyrics; a track with only plain lyrics explains
that instead of opening the window.

## Other controls

- Optional +6 dB PCM output boost
- Optional crossfade for non-gapless queue transitions
- Seeking for local and remote tracks
- Synchronized and plain lyrics
- Cached transport waveform
- Windows System Media Transport Controls
