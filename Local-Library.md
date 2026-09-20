# Local Library

For consistency checks, missing enrichment, and guided MusicBrainz corrections,
see [[Library-Doctor]].

## Supported content

The scanner imports common PCM and compressed formats including FLAC, MP3,
WAV, AIFF, M4A, and Matroska Audio (`.mka`), plus DSF and uncompressed DFF.
Metadata, embedded artwork, ReplayGain tags, CUE sheets, and M3U8 playlists are
supported.

Chaptered MKA files and CUE sheets are represented as independently playable
virtual tracks. The shared physical source is not shown as a duplicate track
when usable chapter or CUE definitions exist.

## Scanning and watching

- Unchanged files are skipped.
- Configured roots are watched recursively.
- Create, change, rename, and delete events update SQLite and the search index.
- Periodic reconciliation protects against lost file-system events.
- Background changes show a refresh action instead of forcibly replacing the
  current view.

## Views

Artists, Albums, Tracks, and Folder structure combine local media with all
configured Orynivo Servers. Source badges and source filters retain the origin
of each row. Artists with equivalent normalized names are unified across local
and Orynivo Server libraries.

The [[Genre Cloud and Infinite Mix|Genre-Cloud-and-Infinite-Mix]] page explains
hierarchical genre discovery, track and album recommendations, and the
source-aware automatically replenished queue.

## Editing library metadata

Orynivo never rewrites your media files. Corrections are stored in the library
database and reapplied after every scan:

- **Bulk editing** in the Tracks table sets the favorite state, the personal
  rating, or the genre for every selected track at once. The genre is a
  library-only override; clearing the field removes it and the next scan restores
  the embedded value. Server-owned tracks store their override on the owning
  server through its authenticated genre endpoint.
- **Review metadata** stores confirmed MusicBrainz folder corrections the same
  way, and **Library Doctor** only ever reports findings until you confirm a
  removal.

## Backups

Settings > Library can export the managed library data as a ZIP archive and
import it again. Audio files are not included; their paths and the configured
library directories are preserved, and a successful import rebuilds the search
index.

**Scheduled backups** create that archive automatically. Choose an enable toggle,
an interval in days, how many backups to keep, and a backup folder (default: a
`backups` folder beneath the per-user data directory), or select **Back up now**
to run one immediately. Orynivo writes the archive, removes older ones beyond the
retention count, and shows the last successful run.

**Cloud backup target** uploads each completed archive to a WebDAV collection as
well. Enter the WebDAV URL, an optional sub-folder, and optional Basic
credentials. The password is stored in the encrypted per-user credential store
and never written to `settings.json`; only plain `http`/`https` URLs without
embedded credentials are accepted. A failed upload leaves the local archive in
place and reports the failure in the status line.

## Data location

The local SQLite database, artwork, waveform data, search index, and caches are
stored beneath the platform-specific Orynivo application-data directory.
