# Playlists and Queue

## Regular playlists

Regular playlists may contain local tracks and stable Orynivo Server track
references. M3U8 import and export preserve missing paths and reject
credential-bearing URLs.

## Smart playlists

Smart playlists support criteria including:

- favourites
- title, artist, and album text
- genre, format, bitrate, and source
- metadata ranges
- play history
- ordering and result limits

Locally stored smart playlists resolve against the combined local and Orynivo
Server library. Remote favourites are supplied by the client when resolving
server-side smart playlists.

A smart playlist can also keep the tracks most similar to a reference track.
The editor shows that reference and its minimum similarity score; **Choose
reference track** replaces it by searching the local library and every
configured Orynivo Server, and **Remove reference** drops it. Server-stored
similarity playlists resolve from that server's own cached feature vectors.

## Up Next

The editable Up Next view is backed by the active playback queue. Entries can
be reordered or removed independently, saved as a playlist, cleared without
stopping the current track, and restored after a wholesale queue replacement.

Tracks, albums, and folders can be dragged onto the Up Next sidebar item.
Credential-bearing remote URLs are converted to stable references whenever
data is persisted.

[[Infinite Mix|Genre-Cloud-and-Infinite-Mix#infinite-mix]] can populate this
same queue from recent listening, favorites, the local library, and reachable
Orynivo Servers. It adds an initial batch and refills in the background as the
queue approaches its end.
