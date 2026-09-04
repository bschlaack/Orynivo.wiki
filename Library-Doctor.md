# Library Doctor

The Library Doctor reviews Orynivo's indexed local library and connected
Orynivo Server libraries for metadata and enrichment problems. Open
**Settings → Library → Review metadata**, then select
**Refresh analysis**. Analysis does not rewrite audio files and runs outside the
UI thread. **Cancel** stops a running analysis between folders or physical-file
checks; starting a new analysis first cancels an older one.

The source column distinguishes local folders from each configured server.
Server findings use the normal authenticated connection and contain compact
counts and finding codes rather than API keys or complete track records. An
older, offline, or not-yet-updated server is reported in the summary and does
not prevent local results from appearing. Remote findings are currently
read-only; update the server to a build that provides `/api/library/doctor` to
include it in analysis.

## Findings

The current analysis groups tracks by their immediate physical album folder and
can report:

- inconsistent or missing album titles and album artists;
- missing track titles or track numbers;
- duplicate track numbers on the same disc;
- missing track ReplayGain values;
- missing MusicBrainz recording identifiers;
- missing cached album artwork;
- missing album-artist images, including stale image paths whose files no
  longer exist; and
- missing physical source files and files that cannot be opened for reading;
  shared sources used by multiple CUE or chapter tracks are checked once; and
- incomplete discs when their tags declare a track total but one or more of
  those numbered positions are absent.
- byte-identical duplicate files when different physical paths share an
  AcoustID fingerprint and file size and a complete SHA-256 comparison matches;
- likely duplicate files when the same comparison cannot be completed; and
- possible alternate files or editions when the fingerprint matches but the
  file size differs; and
- artist-name spellings that share Orynivo's conservative comparison identity
  elsewhere in the library.

An album is not labelled incomplete merely because `TRACKTOTAL` is absent.
This avoids guessing about singles, bonus discs, and older files with sparse
tags.

## Priorities and filters

Each album folder receives the highest priority of its findings:

- **Error** identifies inconsistent core identity or ordering metadata.
- **Warning** identifies an incomplete album, missing numbering, or missing
  ReplayGain that reduces library quality without necessarily preventing
  playback.
- **Information** identifies optional enrichment such as artwork or a
  MusicBrainz recording ID.

Use the priority and finding-type lists above the table together. Changing a
filter reuses the completed analysis and does not rescan the database.

The summary below the table counts the visible errors, warnings, and
informational folders. It therefore updates when a filter changes.

## Correcting album metadata

Select or double-click a folder to open the existing guided MusicBrainz review.
Orynivo compares track count, titles, and available durations with candidate
releases. Album and artist search terms can be edited before searching.

Selecting a candidate shows the current and proposed album identity together
with a track-by-track preview of title and artist changes. Review that preview
before choosing **Apply correction**.

Only an explicitly selected candidate is applied. Corrections are stored as
Orynivo library overrides and survive later scans; source audio tags are not
silently rewritten.

Duplicate findings are candidates for review, not proof that an album should be
removed: compilations can legitimately contain the same recording, while a
different size can indicate another codec, mastering, or edition. ReplayGain
calculation and artwork search remain explicit maintenance actions.
The Doctor reports that work but does not automatically launch expensive audio
analysis, download images, delete files, or merge possible duplicates.
Artist-name variants are likewise review hints only. Punctuation, accents, or
capitalization can reveal likely variants, but Orynivo never merges artist
records automatically from name similarity alone.

Content hashes are calculated only for same-fingerprint, same-size candidates.
Files are read sequentially in bounded blocks, cancellation is checked during
the pass, and no media contents are retained in memory or sent over the network.

## Safety and current scope

- Analysis is read-only.
- MusicBrainz correction requires explicit confirmation.
- No audio file is deleted or modified automatically.
- Remote server findings are read-only; guided correction currently applies to
  the local library only.
- A database or analysis failure is logged and displayed in Settings instead of
  closing Orynivo.
