# Feature Status

Orynivo is developed as a cross-platform music player and self-hosted library
server. Most library, playback, and server functions are intended for everyday
use. Some integrations remain experimental or depend on platform and external
services.

The supported interface languages are German, English, French, Spanish,
Russian, Simplified Chinese, and Hindi. New user-facing features must update every
language resource before release.

## Intended for everyday use

- Local music libraries, folders, artists, albums, tracks, search, favorites,
  playlists, playback history, and the editable queue
- Multiple user profiles with background synchronization of personal state
  across Orynivo clients
- Orynivo Server browsing and authenticated streaming on the local network
- PCM playback, ReplayGain, the parametric equalizer, and output profiles
- WASAPI and ASIO/cwASIO on Windows, OpenAL and direct ALSA on Linux, and
  OpenAL output on macOS
- Internet radio, podcasts, lyrics, the Genre Cloud, and Infinite Mix
- Similar-title and Mood Mix recommendations (after the library's audio
  features have been analyzed; the first calculation may take longer)
- Signed release manifests, library backup, and update checks

Hardware, drivers, media files, network shares, and library sizes vary widely.
Please report reproducible problems through the
[bug-report form](https://github.com/bschlaack/Orynivo/issues/new?template=bug_report.yml).

## Experimental

### Native AirPlay 2 sender

Native AirPlay 2 output is experimental. Continuous playback, seeking from
Orynivo, metadata, artwork, volume, and receiver-side Play/Pause/Next/Previous
have been verified with a Sonos stereo pair. Other receivers, firmware
versions, speaker groups, and network layouts may behave differently.

Receiver-originated timeline seeking is not yet synchronized because it needs
a separate DACP control endpoint. AirPlay output currently does not use
Orynivo's parametric equalizer or gapless transitions. Keep another output
profile available as a fallback.

## Integration- and provider-dependent

- Artist information, covers, lyrics, MusicBrainz data, radio, and podcast
  discovery depend on their external providers and may be rate-limited or
  temporarily unavailable.
- AI Chat needs a separately configured OpenAI-compatible service. MCP exposes
  only the tools enabled by the user.
- Plex behavior depends on the connected server version and its available
  music libraries.
- Native DSD support depends on the operating system, driver, audio interface,
  source format, and supported sample rates.

## Not currently implemented

- Kernel Streaming output
- Receiver-originated AirPlay timeline seeking through DACP
- Native DSD output on macOS
- DST-compressed DFF playback through the native DSD path

For platform-specific requirements and limitations, see [[Audio-Output]] and
[[Installation]].
