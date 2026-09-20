# Plex, Radio, and Podcasts

## Plex

Configure one or more Plex Media Servers in Settings. Orynivo exposes music
libraries as Artists, Albums, Tracks, and lazily loaded Folders. Plex tokens are
stored through the platform credential store and must not be written to normal
settings or logs.

Multi-part Plex tracks remain one logical playback item.

## Internet Radio

Internet Radio uses the public Radio Browser service. Stations can be searched,
filtered by normalized genres, saved under Own Radios, and played through the
normal FFmpeg PCM path. ICY metadata updates the transport and supported system
media overlays.

## Podcasts

Podcast discovery uses Apple's public catalog. Episode playback URLs and
metadata come from RSS/Atom feeds. Subscriptions, episode progress, completion
state, and resume positions are stored locally.

Podcast search supports category and language filters. Episode lists are sorted
newest first.

Episodes can be downloaded for offline playback from their row context menu.
Downloaded episodes play from the local cache and are marked in the status
column. Settings > Library sets the cache size limit; when it is exceeded the
least recently used downloads are removed first.
