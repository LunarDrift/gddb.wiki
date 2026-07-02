# deadabase API Reference

Base URL: `http://localhost:8080`

All endpoints return JSON and respond to `GET` requests only.

---

## Shows

### `GET /shows/{value}`

Returns a single show. The `{value}` segment is dispatched based on whether it parses as an ID or a date(YYYY-MM-DD):

| Example | Behavior |
|---|---|
| `GET /shows/756` | Looks up by show ID |
| `GET /shows/1995-07-09` | Looks up by date (if not a valid ID) |

There's also a dedicated shortcut:

| Endpoint | Description |
|---|---|
| `GET /shows/random` | Returns a random show |

**Examples**

```bash
curl http://localhost:8080/shows/756
curl http://localhost:8080/shows/random
```

**Response**

```json
{
  "show_id": 756,
  "date": "1985-07-01",
  "venue": "Merriweather Post Pavilion",
  "city": "Columbia",
  "state": "MD",
  "notes": "",
  "sets": [
    {
      "set_name": "set_1",
      "songs": [
        "Dancing In The Street",
        "Dupree's Diamond Blues",
        "Walkin' Blues"
      ]
    },
    {
      "set_name": "set_2",
      "songs": [
        "Scarlet Begonias > Fire On The Mountain"
      ]
    },
    {
      "set_name": "encore",
      "songs": [
        "(I Can't Get No) Satisfaction > It's All Over Now, Baby Blue"
      ]
    }
  ],
  "footnotes": {}
}
```

Songs that segue into each other within a set are represented as a single string joined with ` > `. `footnotes` is keyed by marker when present, empty object otherwise.

### `GET /shows`

Returns a filtered list of shows. Query parameters can be combined.

| Parameter | Type | Description | Example |
|---|---|---|---|
| `date` | string | Exact show date | `date=1995-07-09` |
| `start_date` / `end_date` | string | Shows within a date range | `start_date=1970-01-01&end_date=1970-01-31` |
| `song` | string | Shows where this song was played | `song=werewolve` |
| `set_name` | string | Shows containing a given set (e.g. acoustic, encore) | `set_name=acoustic` |
| `venue` | string | Shows at a venue matching this name | `venue=dream` |
| `has_notes` | bool | Shows that have notes attached | `has_notes=true` |
| `year` | int | Shows from a given year | `year=1973` |
| `state` | string | Shows in a given state or country | `state=IL` |

**Examples**

```bash
curl "http://localhost:8080/shows?date=1995-07-09"
curl "http://localhost:8080/shows?start_date=1970-01-01&end_date=1970-01-31"
curl "http://localhost:8080/shows?song=werewolve"
curl "http://localhost:8080/shows?set_name=acoustic"
curl "http://localhost:8080/shows?venue=dream"
curl "http://localhost:8080/shows?has_notes=true"
curl "http://localhost:8080/shows?year=1973"
curl "http://localhost:8080/shows?state=IL"
curl "http://localhost:8080/shows?year=1973&state=CA"
```

**Response**

```json
[
  {
    "show_id": 1255,
    "date": "1978-04-19",
    "venue": "Veterans Memorial Auditorium",
    "city": "Columbus",
    "state": "OH",
    "notes": ""
  },
  {
    "show_id": 1252,
    "date": "1978-04-24",
    "venue": "Horton Field House, Illinois State University",
    "city": "Normal",
    "state": "IL",
    "notes": "Dave's Picks Volume 7"
  }
]
```

Note this is a summary shape — no `sets` included. Fetch the individual show by its ID or date (`GET /shows/{value}`) for the full setlist.

---

## Songs

### `GET /songs/{name}`

Returns stats for a single song.

**Example**

```bash
curl http://localhost:8080/songs/althea
```

**Response**

```json
{
  "times_played": 271,
  "first_played": "1979-08-04",
  "last_played": "1995-07-08"
}
```

### `GET /songs`

Returns a filtered/sorted list of songs. Query parameters split into **filters** (narrow the result set) and **directives** (change how results are sorted).

| Parameter | Kind | Description | Example |
|---|---|---|---|
| `sort` | directive | Sort order for results (e.g. `most_played`) | `sort=most_played` |
| `set_name` | filter | Restrict to songs played within a given set | `set_name=encore` |
| `venue` | filter | Songs played at a given venue | `venue=dream` |
| `played_lt` | filter | Songs played fewer than N times | `played_lt=30` |

**Examples**

```bash
curl "http://localhost:8080/songs?sort=most_played"
curl "http://localhost:8080/songs?sort=most_played&set_name=encore"
curl "http://localhost:8080/songs?venue=dream"
curl "http://localhost:8080/songs?played_lt=30"
```

**Response**

```json
[
  {
    "song": "China Cat Sunflower > I Know You Rider",
    "times_played": 420
  },
  {
    "song": "Jack Straw",
    "times_played": 410
  },
  {
    "song": "Tennessee Jed",
    "times_played": 398
  }
]
```

---

## Stats

| Endpoint | Description |
|---|---|
| `GET /stats/songs-per-city` | Returns unique song counts grouped by city |

**Example**

```bash
curl http://localhost:8080/stats/songs-per-city
```

**Response**

```json
[
  {
    "city": "San Francisco",
    "state_or_country": "CA",
    "unique_song_count": 531
  },
  {
    "city": "Oakland",
    "state_or_country": "CA",
    "unique_song_count": 438
  }
]
```
