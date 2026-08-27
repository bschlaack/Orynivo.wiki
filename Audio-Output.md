# Audio Output

## AirPlay and AirPlay 2

AirPlay output profiles discover receivers advertised through `_raop._tcp`.
On Windows, Orynivo prefers its bundled native AirPlay 2 bridge and otherwise
falls back to a separately installed compatible `raop_play` helper. The native
path decodes audio to 44.1 kHz, 16-bit stereo PCM and applies Orynivo volume and
ReplayGain before encrypted ALAC transmission. Orynivo also sends title,
artist, album, and available JPEG/PNG cover artwork to the receiver's
now-playing display. Play, Pause, Next, and Previous actions made in the Sonos
app are sent back over the authenticated AirPlay event channel and control
Orynivo's shared transport. After a receiver-side pause, Play rebuilds the
AirPlay session at the current position for Sonos compatibility. Timeline
seeking initiated by the receiver app is
not yet synchronized because AirPlay exposes it through a separate DACP control
endpoint rather than that event channel.

> **Experimental:** Native AirPlay 2 support is based on interoperability
> research because Apple does not publish a complete sender specification.
> Continuous playback, seeking, and stereo-pair output have been verified with
> the tested Sonos receiver. Other receiver models, firmware versions, speaker
> groups, and network configurations may behave differently. Keep a local
> output profile available as a fallback.

AirPlay output currently does not support Orynivo's parametric equalizer or
gapless transitions. Discovery and session setup also depend on multicast DNS,
PTP, and receiver-selected network ports being permitted between the computer
and receiver.

## Windows

- **WASAPI exclusive** for PCM playback
- **cwASIO** through the bundled MIT-licensed bridge
- **Steinberg ASIO** when the optional SDK-based bridge is available

WASAPI selects a supported rate and precision for the endpoint. ASIO and
cwASIO query driver capabilities before opening a stream.

## Linux

- **OpenAL** for system-routed output through PipeWire, PulseAudio, or ALSA
- **Direct ALSA** for exclusive exact-rate PCM and native DSD/DoP

Direct ALSA profiles use `alsa:` device identifiers. Other non-Windows profile
IDs select OpenAL.

## macOS

PCM playback uses Apple's system OpenAL framework. Native DSD output is not
available. FFmpeg discovery works even when Finder launches the app with a
minimal `PATH`.

## DSD

- Windows: native stereo DSF and uncompressed DFF through ASIO/cwASIO
- Linux: native `DSD_U32_BE` through direct ALSA, with DoP fallback
- macOS: DSD-to-PCM conversion through FFmpeg

DST-compressed DFF is not played natively. Native DSD and DoP remain
bit-perfect and bypass volume, ReplayGain, PCM boost, and equalization.
