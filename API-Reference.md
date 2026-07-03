# deadabase API Reference

Base URL: `http://localhost:8080`

All endpoints return JSON and respond to `GET` requests only.
Songs that segue into each other within a set are represented as a single string joined with ` > `. `footnotes` is keyed by marker when present, empty object otherwise.

---

## Shows

### `GET /shows/{id}`

Returns a single show.
| Example | Behavior |
|---|---|
| `curl http://localhost:8080/shows/756` | Search by show ID. |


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
        "Walkin' Blues",
        "Jack-a-Roe",
        "My Brother Esau",
        "Stagger Lee",
        "Let It Grow > Keep Your Day Job"
      ]
    },
    {
      "set_name": "set_2",
      "songs": [
        "Scarlet Begonias > Fire On The Mountain",
        "Playing In The Band > Uncle John's Band > drums > space > Dear Mr. Fantasy > Going Down The Road Feeling Bad > Good Lovin'"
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

### `GET /shows/{date}`

Returns a list of show results. Some dates have multiple shows (Early/Late shows).

| Example | Description |
|---|---|
| `curl http://localhost:8080/shows/1968-06-14` | Search by date. YYYY-MM-DD |


**Response**

```json
[
  {
    "show_id": 2051,
    "date": "1968-06-14",
    "venue": "Fillmore East",
    "city": "New York",
    "state": "NY",
    "notes": "",
    "sets": [
      {
        "set_name": "set_1",
        "songs": [
          "Morning Dew",
          "Cryptical Envelopment > The Other One > Cryptical Envelopment > New Potato Caboose"
        ]
      }
    ],
    "footnotes": {}
  },
  {
    "show_id": 2244,
    "date": "1968-06-14",
    "venue": "Fillmore East",
    "city": "New York",
    "state": "NY",
    "notes": "",
    "sets": [
      {
        "set_name": "set_1",
        "songs": [
          "Feedback > The Eleven > Saint Stephen",
          "Alligator > Turn On Your Lovelight > Caution (Do Not Stop On Tracks) > drums > Caution (Do Not Stop On Tracks) > Feedback"
        ]
      }
    ],
    "footnotes": {}
  }
]
```

### `GET /shows/random`

Returns a random single show object.

| Example | Description |
|---|---|
| `curl http://localhost:8080/shows/random` | Returns a random show. |


**Response**

```json
{
  "show_id": 957,
  "date": "1982-11-26",
  "venue": "Bob Marley Performing Arts Center",
  "city": "Montego Bay",
  "state": "Jamaica",
  "notes": "Jamaica World Music Festival - 4:30 to 7:00 AM - often labeled as 11/25",
  "sets": [
    {
      "set_name": "set_1",
      "songs": [
        "Sugaree > New Minglewood Blues",
        "Loser",
        "Man Smart (Woman Smarter)",
        "Althea > Let It Grow"
      ]
    },
    {
      "set_name": "set_2",
      "songs": [
        "Samson And Delilah",
        "Scarlet Begonias > Fire On The Mountain > drums > space > Throwing Stones > Not Fade Away > Black Peter > Good Lovin'"
      ]
    }
  ],
  "footnotes": {}
}
```

### `GET /shows`

Returns a filtered list of shows. Some query parameters can be combined - e.g. `/shows?year=&state=`

| Parameter | Type | Description | Example |
|---|---|---|---|
| `start_date` / `end_date` | string | Shows within a date range | `start_date=1970-01-01&end_date=1970-01-31` |
| `song` | string | Shows where this song was played | `song=althea` |
| `set_name` | string | Shows containing a given set (e.g. acoustic, encore) | `set_name=acoustic` |
| `venue` | string | Shows at a venue matching this name | `venue=fillmore` |
| `has_notes` | bool | Shows that have notes attached | `has_notes=true` |
| `year` | int | Shows from a given year | `year=1973` |
| `state` | string | Shows in a given state or country | `state=IL` |

**Examples**

```bash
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

Note this is a summary shape - no `sets` included. Fetch the individual show by its ID or date (`GET /shows/{value}`) for the full setlist.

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
