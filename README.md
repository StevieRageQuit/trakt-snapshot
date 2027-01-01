# trakt-snapshot

An hourly copy of one Trakt account's watch data, written by a home automation job so that the
[nuvio-uk-police-catalogues](https://github.com/StevieRageQuit/nuvio-uk-police-catalogues) refresh can see more than
the newest 25 items that Trakt's public endpoints return.

The job only reads from Trakt. It checks `/sync/last_activities` at about :45 past each hour, re-reads the lists that
changed, does a full re-read once a day, and commits only files whose contents changed.

## Files (`snapshot/`)

| File | Trakt endpoint (authenticated, all pages) |
|---|---|
| `watched_shows.json` | `/sync/watched/shows` (with seasons and episodes) |
| `watched_movies.json` | `/sync/watched/movies` |
| `history_episodes.json` | `/sync/history/episodes` |
| `ratings_movies.json` | `/sync/ratings/movies` |
| `ratings_shows.json` | `/sync/ratings/shows` |
| `watchlist.json` | `/sync/watchlist` |
| `manifest.json` | when the job last checked, and each file's count and time |

Each data file is:

```json
{"generated_at": "2026-12-11T20:45:03Z", "endpoint": "/sync/watched/shows", "count": 63, "items": [ ...Trakt's own JSON... ]}
```

`manifest.json` is rewritten whenever data changes and at least once a day, so `checked_at` older than about
26 hours means the job has stopped.

## `snapshot/nuvio_library.json`

A copy of one Nuvio library (profile 1), written by a separate hourly job at about :40. It only reads from Nuvio. It is not
listed in `manifest.json`.

```json
{"generated_at": "...", "checked_at": "...", "count": 53, "items": [{"content_id": "tt0000000", "content_type": "series",
 "name": "...", "status": "...", "added_at": ..., "status_updated_at": ...}]}
```

- `generated_at`: when the library last changed.
- `checked_at`: when the job last confirmed the library and wrote this file. The file is rewritten when the library changes
  and otherwise about once a day, so `checked_at` is normally under 25 hours old. Over 48 hours means the job has stopped.
- Nothing is committed if a read fails, comes back empty or holds less than half the last count. The last good file stays.
