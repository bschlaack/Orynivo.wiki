# Orynivo Server

Orynivo Server is a headless ASP.NET Core service for Windows, Linux, and macOS.
It scans local directories and exposes authenticated catalog, artwork, playlist,
search, waveform, lyrics-cache, and audio-streaming endpoints.

## Basic configuration

Edit the `Orynivo` section in `appsettings.json`:

```json
{
  "Orynivo": {
    "ApiKey": "replace-with-a-random-key",
    "LibraryPaths": ["/music"],
    "ScanOnStartup": true,
    "BackupSchedule": {
      "Enabled": false,
      "IntervalDays": 7,
      "RetentionCount": 3,
      "Directory": ""
    },
    "ServerName": "Music Server"
  }
}
```

The default address is `http://0.0.0.0:5280`. Every endpoint except
`/api/health` requires the API key.

## Linux service

DEB and RPM packages install under `/usr/lib/orynivo-server`, use
`/etc/orynivo-server/appsettings.json`, and run as the dedicated
`orynivo-server` system user. Persistent data is stored under
`/var/lib/orynivo-server`.

## Desktop connection

For Caddy/nginx HTTPS, streaming and authenticated MCP access, see
[[Server-Behind-a-Reverse-Proxy]].

Open **Settings → Library → Orynivo Server**, enter the server URL and API key,
and test the connection. Remote directories and scans can be managed from the
same dialog.

Remote rows are merged into the shared library views. Credentials remain in
client configuration and credential-bearing stream URLs must never be stored in
playlists, the playback queue, logs, or model-visible tool output.

## Structured search endpoint

Current desktop clients use the authenticated endpoint below for filtered MCP
and AI Chat searches against a remote library:

```text
GET /api/search/structured
```

It accepts these optional query parameters:

| Parameter            | Meaning                                                                      |
| -------------------- | ---------------------------------------------------------------------------- |
| `q`                  | Free-text artist, album, or track query.                                     |
| `type`               | `all`, `tracks`, `albums`, or `artists`.                                     |
| `yearFrom`, `yearTo` | Inclusive release-year range.                                                |
| `addedFrom`          | Inclusive Unix timestamp for the library-added time.                         |
| `addedBefore`        | Exclusive Unix timestamp for the library-added time.                         |
| `sort`               | `relevance`, `added_desc`, `added_asc`, `year_desc`, `year_asc`, or `title`. |
| `limit`              | Maximum results per category; clamped to `1`–`50`.                           |

The request must provide a query, filter, or sort order. The endpoint requires
the same `X-Api-Key` authentication as the other server API routes. The desktop
client converts the human-readable ISO-8601 dates accepted by `search_library`
to the timestamp boundaries used here.

Example:

```bash
curl -G 'http://server:5280/api/search/structured' \
  -H 'X-Api-Key: YOUR_API_KEY' \
  --data-urlencode 'type=albums' \
  --data-urlencode 'yearFrom=1998' \
  --data-urlencode 'yearTo=1998' \
  --data-urlencode 'sort=title' \
  --data-urlencode 'limit=20'
```

## Cross-device resume

Each profile has its own last playback position per track. The client publishes
it at most every 20 seconds through the authenticated
`PUT /api/tracks/{id}/position` and reads it with
`GET /api/tracks/{id}/position`; only a position and timestamp are stored, never
a stream URL or API key. Starting such a track on another device offers a
**Resume** action in the transport when the stored position is meaningfully
ahead.

## Updates

Remote server updates are opt-in and use signed, hash-verified DEB/RPM bundles.
See [[Updates-and-Releases]].
