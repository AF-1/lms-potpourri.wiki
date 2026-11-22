PotPourri offers commands for external apps, plugins and applets. They are standard LMS requests, so they work with JSON-RPC (`POST http://<server>:9000/jsonrpc.js`), the LMS CLI and plugin code.

See also: [all plugins with an external API](https://github.com/AF-1/sobras/wiki/External-API-Overview)

The examples use JSON-RPC. The first element of `params` is the player ID. Use `-` for commands that do not need a player.

<br>

## Tracks with similar titles

These commands return tracks whose title is similar to the title of a given track, for example other versions, live recordings or remixes of the same song. `potpourri getsimilartracktitlesbysameartist` only looks at tracks by the same artist, `potpourri getsimilartracktitles` looks at tracks by any artist.

| Command | Finds |
|---|---|
| `potpourri getsimilartracktitlesbysameartist` | tracks by the same artist whose title is similar to the title of the given track |
| `potpourri getsimilartracktitles` | tracks by any artist whose title is similar to the title of the given track |

Both commands do not need a player. They are available whether or not the matching context menu items are enabled in the PotPourri settings.

<br>

Parameter:

| Name | Description |
|---|---|
| `track_id` | required, LMS track ID. The prefix `track_id:` is mandatory. |

~~~json
{"id": 1, "method": "slim.request", "params": ["-", ["potpourri", "getsimilartracktitlesbysameartist", "track_id:12345"]]}
{"id": 1, "method": "slim.request", "params": ["-", ["potpourri", "getsimilartracktitles", "track_id:12345"]]}
~~~

<br>

Result:

| Field | Description |
|---|---|
| `count` | number of similar tracks found |
| `similartracks_loop` | list of the similar tracks. Not included if `count` is 0. |
| `scanning` | `1` while a library scan is running. `count` is 0 then. |

<br>

Fields of each entry in `similartracks_loop`:

| Field | Description |
|---|---|
| `id` | LMS track ID |
| `title` | track title |
| `artist_id` | LMS ID of the track artist. Only included if the track has an artist. |
| `artist` | name of the track artist. Only included if the track has an artist. |
| `album_id` | LMS album ID |
| `album` | album title |
| `coverid` | cover ID for artwork requests. Only included if the track has artwork. |
| `rating` | rating on the 0 to 100 scale. Only included if the plugin Ratings Light is enabled and the track is rated. |

<br>

Example result (shortened, the values are made up):

~~~json
{
  "count": 2,
  "similartracks_loop": [
    {"id": 2001, "title": "Some Song (Live)", "artist_id": 17, "artist": "Some Artist", "album_id": 42, "album": "Live Album", "coverid": "a1b2c3d4", "rating": 80},
    {"id": 2002, "title": "Some Song", "artist_id": 18, "artist": "Other Artist", "album_id": 43, "album": "Other Album"}
  ]
}
~~~

<br>

### Notes

- The track with the given `track_id` is never part of the result.
- A missing, non-numeric or unknown `track_id` returns an error and is logged.
- If the track has no similar tracks, `count` is 0 and `similartracks_loop` is not included.
- Not available while a library scan is running. Returns `count:0` and `scanning:1`.

<br><br>

## How similar titles are found

1. The title of the given track and of each candidate is normalised: text in brackets and parentheses is removed, version suffixes such as "live", "remix", "deluxe version" or "bonus track" are removed, and the case is ignored.
2. PotPourri determines the longest common substring of the two normalised titles. It must be longer than 3 characters.
3. The similarity is the length of that substring in relation to the shorter of the two titles, in percent. A track is a match if the similarity is at least the similarity threshold. The default is **85**. The threshold is the plugin preference `similaritythreshold`, which has no setting in the web UI.

<br>

Differences between the two commands:

| | `getsimilartracktitlesbysameartist` | `getsimilartracktitles` |
|---|---|---|
| Candidates | tracks linked to the artist of the given track, in any role (e.g. artist, album artist, composer) | tracks whose title contains the normalised title of the given track, at most **300** candidates. Playlists, directories and similar items are excluded. |
| Order of the result | most recently played first, never played tracks last | by artist name |
| Empty result if | the given track has no artist | the normalised title is shorter than 4 characters |

The search in `getsimilartracktitles` is limited to 300 candidates. For very common titles the result may therefore not contain every match.

<br><br>

## Typical use

1. Call the command with the `track_id` of the current track.
2. The entries already contain title, artist, album and cover ID, so you can show the list directly.
3. To play a track from the list or add it to a playlist, use the standard LMS commands, e.g. `playlistcontrol`, with the `id` of the entry.