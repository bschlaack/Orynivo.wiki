# User profiles

Orynivo supports multiple local user profiles while sharing the same music
library. Each profile has its own favorites, ratings, listening history,
recommendations, Infinite Mix settings, and server-profile mapping.

## First start and migration

On the first start, Orynivo asks for the profile name. Existing personal data
can be migrated into that profile. The migration includes favorites, ratings,
playback history, and Infinite Mix preferences; shared library metadata and
artwork are not duplicated.

## Server profiles and synchronization

Select the active local profile under **Settings > User profiles**. When an
Orynivo Server connection is edited, the connection dialog loads the profiles
advertised by that server and lets you choose the matching server profile.

Favorites for tracks, albums, and artists, as well as playback history, are
synchronized in the background. On another device using the same profile, the
history is merged locally and feeds the same recommendations and smart
playlists. Synchronization is deduplicated and does not block playback.

Creating, renaming, or deleting server profiles is performed in the server
configuration or through its authenticated API. The desktop selects the
profile used for the connection.
