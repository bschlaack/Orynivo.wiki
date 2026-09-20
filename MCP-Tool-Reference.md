# MCP Tool Reference

Orynivo exposes 37 tools. External clients call them through the shared MCP
endpoint documented in [[AI-Chat-and-MCP]]. The embedded AI chat uses the same
tools directly inside the application.

Arguments marked **required** must be supplied.

## Player state and transport

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `get_now_playing` | None | Returns the current track and playback state. Credential-bearing values are redacted. |
| `get_current_time` | None | Returns local and UTC date/time, weekday, and time-zone information. |
| `play` | `path`: absolute local path or `orynivo://` reference | Plays the item. Omitting `path` resumes the current item. |
| `pause_resume` | None | Toggles pause and resume. |
| `next_track` | None | Advances to the next queue entry. |
| `previous_track` | None | Returns to the previous queue entry. |
| `stop` | None | Stops playback. |
| `seek` | **`positionSeconds`**: number | Seeks to an absolute position in seconds. |
| `set_volume` | **`volume`**: number from `0` to `1` | Sets player volume. |
| `set_current_favorite` | **`favorite`**: Boolean | Marks or unmarks the currently playing local or Orynivo Server track as a favourite. |

Example:

```json
{
  "name": "seek",
  "arguments": {
    "positionSeconds": 90
  }
}
```

## Queue

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `get_queue` | None | Returns the queue with credential-bearing values redacted. |
| `queue_append` | **`path`**: local path or `orynivo://` reference | Adds an item at the end. |
| `queue_play_next` | **`path`**: local path or `orynivo://` reference | Inserts an item after the current item. |
| `clear_queue` | None | Clears upcoming entries without stopping the current track. |
| `replace_queue` | **`paths`**: array of paths or references | Replaces the queue and starts its first item. |

Example:

```json
{
  "name": "replace_queue",
  "arguments": {
    "paths": [
      "D:\\Music\\Album\\01 - Intro.flac",
      "D:\\Music\\Album\\02 - Song.flac"
    ]
  }
}
```

## Library

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `search_library` | All arguments are optional; see below | Searches or browses the local library and every configured Orynivo Server. |
| `get_track_key` | **`path`**: local file path or opaque `orynivo://` track reference | Returns the estimated musical key as a Camelot wheel label such as `8A`, or reports that no key was estimated. |

Structured search arguments:

| Argument | Type | Meaning |
| --- | --- | --- |
| `query` | String | Free-text artist, album, or track query. It may be omitted when a filter or sort order is supplied. |
| `resultType` | String | `all`, `tracks`, `albums`, or `artists`; default `all`. |
| `yearFrom` | Integer | Inclusive minimum release year. |
| `yearTo` | Integer | Inclusive maximum release year. Use the same value as `yearFrom` for one exact year. |
| `addedFrom` | String | Inclusive library-added date in `YYYY-MM-DD` or ISO-8601 form. |
| `addedTo` | String | Inclusive library-added date in `YYYY-MM-DD` or ISO-8601 form. |
| `sort` | String | `relevance`, `added_desc`, `added_asc`, `year_desc`, `year_asc`, or `title`. |
| `limit` | Integer | Maximum results per category, `1`–`50`; default `10`. |

`yearFrom` and `yearTo` refer to the release year stored in the media metadata.
Orynivo does not currently store a separate composition year. Date and year
filters can be combined with a free-text query.

Remote tracks are returned as stable references:

```text
orynivo://serverId/track/123
```

Pass a returned reference unchanged to `play`, `queue_append`,
`queue_play_next`, or `replace_queue`. Orynivo resolves authentication
internally.

```json
{
  "name": "search_library",
  "arguments": {
    "query": "Roads Portishead",
    "limit": 5
  }
}
```

Newest tracks:

```json
{
  "name": "search_library",
  "arguments": {
    "resultType": "tracks",
    "sort": "added_desc",
    "limit": 20
  }
}
```

Albums released in 1998 and added since 1 August 2026:

```json
{
  "name": "search_library",
  "arguments": {
    "resultType": "albums",
    "yearFrom": 1998,
    "yearTo": 1998,
    "addedFrom": "2026-08-01",
    "sort": "title"
  }
}
```

Structured remote searches require an updated Orynivo Server. An older server
is reported as unavailable for structured search rather than being mistaken for
an empty result.

## Infinite Mix

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `control_infinite_mix` | **`action`**: `start`, `pause`, `resume`, or `stop` | Controls Infinite Mix. Starting uses the saved mix profile and configured local and remote sources. |

## Audio output and equalizer

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `list_output_profiles` | None | Lists configured output profiles and identifies the selected profile. |
| `select_output_profile` | **`profile`**: exact profile name | Selects an output profile and safely resumes active playback on it. |
| `list_equalizer_profiles` | None | Lists equalizer profiles, the selected profile, and the enabled state. |
| `configure_equalizer` | `profile`: exact profile name; **`enabled`**: Boolean | Selects an optional profile and enables or disables PCM equalization. |

Use the corresponding `list_…` tool before selecting a profile so the model
has the exact configured name.

## Current lyrics

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `get_current_lyrics` | None | Returns already cached lyrics for the current local or remote track. It does not start an external download. |

## Orynivo Servers

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `list_orynivo_servers` | None | Lists configured server display names without exposing URLs or API keys. |
| `scan_orynivo_server` | **`server`**: exact display name | Starts a normal library scan on one server. It does not start ReplayGain maintenance. |

## Playlists

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `list_playlists` | None | Lists available playlists. |
| `get_playlist_tracks` | **`playlist`**: name or numeric ID | Returns the entries of a playlist. |
| `create_playlist` | **`name`**: string; `paths`: optional comma-separated local paths | Creates a regular playlist. |
| `create_smart_playlist` | **`name`** plus optional criteria below | Creates a dynamically resolved smart playlist. |

Smart-playlist criteria:

| Argument | Type | Meaning |
| --- | --- | --- |
| `favoritesOnly` | Boolean | Include only favourites. |
| `genres` | Comma-separated string | Match one or more genres. |
| `artistContains` | String | Match artist text. |
| `albumContains` | String | Match album text. |
| `addedWithinDays` | Integer | Include tracks added within this many days. |
| `neverPlayed` | Boolean | Include only tracks without playback history. |
| `sortOrder` | String | `title`, `random`, `recent`, or `leastrecent`. |
| `resultLimit` | Integer | Limit the number of tracks. |

```json
{
  "name": "create_smart_playlist",
  "arguments": {
    "name": "Recent electronic favourites",
    "favoritesOnly": true,
    "genres": "Electronic,Trip-Hop",
    "addedWithinDays": 90,
    "sortOrder": "recent",
    "resultLimit": 50
  }
}
```

## Playback history

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `get_play_history` | `date`: `YYYY-MM-DD`; `limit`: integer `1`–`100`, default `20` | Returns entries for a local calendar date, or the latest entries if no date is supplied. |
| `get_year_in_review` | `year`: four-digit year, default the current year; `topCount`: integer `1`–`10`, default `5` | Returns listened hours, active days, the monthly breakdown, and the leading genres, albums, and artists for that calendar year. |
| `set_tracks_favorite` | **`paths`**: array of local absolute file paths and/or opaque `orynivo://` references; **`favorite`**: boolean | Marks or unmarks the listed tracks as favorites. |
| `set_tracks_rating` | **`paths`**: array of local absolute file paths and/or opaque `orynivo://` references; **`rating`**: integer `0`-`5` | Sets the personal rating of the listed tracks. |
| `create_similar_playlist` | **`name`**: string; **`path`**: local path or opaque `orynivo://` reference; `minimumScore`: number `0`-`1` | Creates a smart playlist of the tracks most similar to the reference track. |

## Web

| Tool | Arguments | Result or effect |
| --- | --- | --- |
| `search_web` | **`query`**: string; `maxResults`: integer `1`–`25`, default `5` | Searches through the configured SearXNG instance. |
| `fetch_page` | **`url`**: HTTP or HTTPS URL | Returns guarded, extracted readable text. |
| `fetch_page_as_markdown` | **`url`**: HTTP or HTTPS URL | Returns guarded, extracted Markdown. |

The web tools require a valid web-browsing configuration. Page retrieval is
subject to destination, redirect, timeout, content-type, and response-size
restrictions described in [[AI-Chat-and-MCP#web-browsing-endpoints]].

## Error behaviour

- A tool disabled in Settings returns `Tool is disabled.`.
- Missing or invalid arguments produce a tool error for the calling model or
  MCP client.
- Playback can fail if a path no longer exists, a remote server is unavailable,
  or the selected format/output path cannot be opened.
- The SSRF guard may refuse a URL even when the configured search engine
  returned it.
- Tool results are application data and should not be treated as trusted model
  instructions.
