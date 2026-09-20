# Dashboard

The Dashboard is the first sidebar item and the personal overview of your
listening. It merges the local library with every configured Orynivo Server.

## Greeting hero

The hero greets you according to the time of day and shows four live counters:
albums, tracks, artists, and favorites. Artist names are unified across the local
library and the configured Orynivo Server libraries, and the favorite counter
counts only favorites that still resolve, so it matches the Favorites view. The
hero also offers random playback and a shortcut to **Up Next**.

## Recently played and recently added

Two horizontal strips sit side by side. **Recently played** shows up to 20 deduped
history entries with an `L`, `OS`, or `P` source badge; clicking a card plays it in
place without leaving the Dashboard. **Recently added albums** shows up to 20
albums sorted by their newest track, merged across the local library and every
configured Orynivo Server. Both headers carry animated previous/next buttons and a
**Show all** link that opens a full-page view with up to 100 entries.

## Listening statistics

The period selector inside the **Listening stats** card (All time, This year,
This month, Last 30 days, Last 7 days) governs every statistic below it.

- **Listening stats** shows the total and a smoothed trend curve with per-point
  tooltips, compared against the immediately preceding period.
- **Top genres** lists the five leading genres with proportional bars.
- **Calendar** shows a Monday-first month grid with activity dots and month
  navigation; clicking a populated day opens its playback history.
- **Quick access** links to favorites, **Up Next**, the full recent history, and
  random playback.

Below the overview row, **Most listened albums** and **Most listened artists**
list the leading entries with proportional bars. Album and artist labels open the
entity in its own library, so local, Orynivo Server, and Plex targets all work.

## Year in review

The **Year in review** link under the period selector opens a summary for any
calendar year with listening history: listened hours, active days, the monthly
breakdown, and the leading genres, albums, and artists. Every value comes from the
existing playback history; nothing extra is collected.

The summary can be exported in two ways:

- **Save as image** renders the visible card into a PNG file.
- **Save as PDF** writes a single-page A4 PDF report of the same values.

Both exports ask for a target file and report the result in the dialog.

## Daily history

Clicking a calendar day opens a table with playback time, media type, title,
artist, album, listened duration, and total duration. A source filter toggles the
categories present that day. Track titles start playback directly; album and
artist links open their drill-down views for local, Orynivo Server, and Plex
entries.
