# Format reference, version 1

[Home](index.md)

## The file

- Named `learningTrackMetadata.json`, in the top level of the folder you import. It is case-insensitive.
- UTF-8 JSON, at most 10 MB. No comments or trailing commas.
- Properties the app doesn't know are ignored.

If the file can't be read, or has a newer version than the app knows, the app says so and works from file names instead.

## Top level

| Property | Type | Required | Meaning |
|---|---|---|---|
| `version` | integer | yes | `1` |
| `source` | string | no | Folder link or path. Only for people reading the file. |
| `sourceType` | string | no | `google`, `dropbox` or `local`. Only for people reading the file. |
| `songs` | array of [songs](#song) | yes | |
| `playlists` | array of [playlists](#playlist) | no | |

A link in `source` can contain an access key. Leave it out if you don't want to pass that on.

## Song

| Property | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | Unique in the file. See [IDs](#ids). |
| `title` | string | yes | |
| `tracks` | array of [tracks](#track) | yes | The audio files of the song. |
| `loopSets` | array of [loop sets](#loop-set) | no | |

A song with none of its audio files in the folder is skipped.

## Track

| Property | Type | Required | Meaning |
|---|---|---|---|
| `path` | string | yes | Path from the top of the folder, with `/` between folders, such as `Shine/Shine - Bass.mp3`. |
| `part` | string | yes | See below. |

- Use the file's exact spelling. A path that differs only in capitals still matches.
- Audio files are `.mp3`, `.m4a`, `.aac`, `.wav`, `.flac`, `.ogg`, `.aif` and `.aiff`. Files whose names start with `.` are ignored.
- List each file once. If two songs list it, the first one gets it.
- Audio files you don't list are still imported, inferred from their names.

The standard parts are `Tenor`, `Lead`, `Baritone`, `Bass` and `Mix` (all parts together). Any other text is a part of its own, such as `Descant` or `Tenor (Missing)`. Write `Baritone` in full: `Bari` would count as a separate part.

## Loop set

A loop is a section of a track to practice on repeat. A loop set is a list of loops and the tracks that use it. Tracks of one song can share a set if their timing matches.

| Property | Type | Required | Meaning |
|---|---|---|---|
| `tracks` | array of strings | yes | Paths of tracks of this song. |
| `loops` | array of loops | yes | In play order. |

Each loop has:

| Property | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes | Such as `Intro` or `Tag`. |
| `start` | number | yes | Seconds from the start of the track. |
| `end` | number | yes | Seconds, after `start`. |

Put each track in at most one loop set.

## Playlist

| Property | Type | Required | Meaning |
|---|---|---|---|
| `id` | string | yes | Unique in the file. |
| `name` | string | yes | |
| `folder` | string | no | The subfolder this playlist gathers, if any, such as `Christmas` or `Christmas/Quartet`. Folders for a single part are left out of it. Songs found there later are added to it. If the folder is renamed, the app uses the one that holds most of the playlist's songs. |
| `songs` | array of strings | yes | Song IDs, in play order. |

Without `playlists`, the app makes them from the folder layout. With them, put every song in at least one. A playlist with no songs in the folder is skipped.

## IDs

Any non-empty text that is unique among songs, or among playlists. Don't start one with `local:` or `guess:`, which the app uses itself.

**Keep IDs the same when you edit a file.** They are how the app tells that a song was renamed and not replaced.

## Updates

When the file changes, people who imported the folder get the changes on their next sync. Where they changed the same thing themselves, their folder setting decides whether to ask, keep theirs or use the file's.
