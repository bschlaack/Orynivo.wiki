# Security and Privacy

## Credentials

- Plex tokens use the platform credential store.
- Streaming and AI provider secrets must not be logged.
- Credential-bearing URLs must not be persisted in queues, playlists, settings,
  documentation, or model-visible output.
- Linux compatibility credential stores are process-local only.

## Orynivo Server

Use a strong random API key and expose the server only to trusted networks.
Audio stream URLs may carry the API key for direct FFmpeg use; treat them as
sensitive.

## Scrobbling

Optional Last.fm scrobbling sends played tracks, "now playing" notifications, and
love/unlove changes to Last.fm. The API secret and the session key live only in
the encrypted per-user credential store, and scrobbles are queued locally and
flushed in the background, so playback and artist-information lookups are never
blocked. Love/unlove changes are best effort and are not queued while offline.

## Web browsing

Arbitrary page fetching uses SSRF protection and refuses private, loopback,
link-local, and reserved destinations at connection time. Redirects, response
size, content type, and timeout are bounded.

## Updates

Desktop and server update assets are accepted only after signature and SHA-256
verification. Server helpers accept fixed commands and bounded package paths.

## AI providers

Chat prompts, history, and tool results are transmitted to the configured model
provider. Use a local provider when content must remain on the device. Enable
only the tools required for the intended workflow.
