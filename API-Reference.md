# deadabase API Reference

~~**Base URL**: <https://deadabase.onrender.com>~~

~~Replace the example `localhost:8080` with the base URL~~ unless you've cloned
the repo and are hosting the API server locally.

Only available via local hosting, sorry!

All endpoints return JSON and respond to `GET` requests only.
Songs that segue into each other within a set are represented as a single string
joined with `>`. `footnotes` is keyed by marker when present, empty object otherwise.

---

## Shows

Returns a filtered list of shows.
Note: this is a summary shape - no `sets` included. Fetch the individual show by
its ID (`GET /shows?id=123`) or exact date (`GET /shows?date=1970-04-20`) for
the full setlist.

| Parameter                 | Type   | Description                                                                                               | Example                                            |
| ------------------------- | ------ | --------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `id`                      | int    | Get single show details by its ID.                                                                        | `/shows?id=756`                                    |
| `date`                    | string | Get show details by exact date. (YYYY-MM-DD)                                                              | `/shows?date=1970-06-24`                           |
| `start_date` / `end_date` | string | Shows within a date range.                                                                                | `/shows/start_date=1970-01-01&end_date=1970-01-31` |
| `song`                    | string | Shows where this song was played.                                                                         | `/shows/song=althea`                               |
| `set_name`                | string | Shows containing a given set. (e.g. acoustic, encore)                                                     | `/shows/set_name=acoustic`                         |
| `venue`                   | string | Shows at a venue matching this name.                                                                      | `venue=fillmore`                                   |
| `has_notes`               | bool   | Shows that have notes attached.                                                                           | `/shows/has_notes=true` `/shows/has_notes=false`   |
| `notes`                   | string | Shows that include the given query in their show notes.                                                   | `/shows/notes=benefit`                             |
| `year` / `month` / `day`  | int    | Shows filtered by date parts. Can search using any combination of the 3 parameters.                       | `/shows?year=1973&month=&day=`                     |
| `location`                | string | Shows in a given state or country. States should be standard 2 letter abbreviations. **Case-insensitive** | `/shows/location=NY` `/shows/location=england`     |
| `city`                    | string | Shows from a given city.                                                                                  | `/shows/city=reno`                                 |

---

### `GET /shows`

Returns a paginated list of all available shows.

```bash
curl localhost:8080/shows
```

**Response**:

```json
{
  "count": 2309,
  "next": "/shows?limit=5&offset=5",
  "previous": null,
  "results": [
    {
      "show_id": 2274,
      "date": "1965-12-04",
      "venue": "Big Nig's House",
      "city": "San Jose",
      "location": "CA",
      "notes": "First appearance as The Grateful Dead. San Jose Acid Test."
    },
    {
      "show_id": 2273,
      "date": "1965-12-10",
      "venue": "Fillmore Auditorium",
      "city": "San Francisco",
      "location": "CA",
      "notes": "First show as The Grateful Dead. Mime Troupe Benefit."
    },
    {
      "show_id": 2275,
      "date": "1965-12-11",
      "venue": "The Big Beat",
      "city": "Palo Alto",
      "location": "CA",
      "notes": "Big Beat Acid Test"
    },
    {
      "show_id": 2276,
      "date": "1965-12-18",
      "venue": "Muir Beach Lodge",
      "city": "Muir Beach",
      "location": "CA",
      "notes": "Muir Beach Acid Test"
    },
    {
      "show_id": 2277,
      "date": "1966-01-07",
      "venue": "The Matrix",
      "city": "San Francisco",
      "location": "CA",
      "notes": "This setlist has never been confirmed and there are no recordings."
    }
  ]
}
```

---

### `GET /shows?id=`

Returns details for a single show and setlist if available.

```bash
curl localhost:8080/shows?id=756
```

**Response**:

```json
{
  "show_id": 756,
  "date": "1985-07-01",
  "venue": "Merriweather Post Pavilion",
  "city": "Columbia",
  "location": "MD",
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
      "songs": ["(I Can't Get No) Satisfaction > It's All Over Now, Baby Blue"]
    }
  ],
  "footnotes": {}
}
```

---

### `GET /shows?date=`

Returns a list of show details. Some dates have multiple shows (Early/Late shows).

```bash
curl http://localhost:8080/shows?date=1968-06-14
```

**Response**:

```json
[
  {
    "show_id": 2051,
    "date": "1968-06-14",
    "venue": "Fillmore East",
    "city": "New York",
    "location": "NY",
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
    "location": "NY",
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

---

### `GET /shows?start_date=&end_date=`

Returns a list of shows between the `start_date` and `end_date`.

```bash
curl localhost:8080/shows?start_date=1970-01-01&end_date=1970-12-31
```

**Response**:

```json
{
  "count": 140,
  "next": "/shows?end_date=1970-12-31&limit=5&offset=5&start_date=1970-01-01",
  "previous": null,
  "results": [
    {
      "show_id": 1704,
      "date": "1970-01-02",
      "venue": "Fillmore East",
      "city": "New York",
      "location": "NY",
      "notes": "Dave's Picks Volume 30"
    },
    {
      "show_id": 2252,
      "date": "1970-01-02",
      "venue": "Fillmore East",
      "city": "New York",
      "location": "NY",
      "notes": "Dave's Picks Volume 30"
    },
    {
      "show_id": 1703,
      "date": "1970-01-03",
      "venue": "Fillmore East",
      "city": "New York",
      "location": "NY",
      "notes": "Dave's Picks Volume 30 bonus tracks"
    },
    {
      "show_id": 2253,
      "date": "1970-01-03",
      "venue": "Fillmore East",
      "city": "New York",
      "location": "NY",
      "notes": "Dave's Picks Volume 30 bonus tracks"
    },
    {
      "show_id": 1702,
      "date": "1970-01-10",
      "venue": "Golden Hall, Community Concourse",
      "city": "San Diego",
      "location": "CA",
      "notes": ""
    }
  ]
}
```

---

### `GET /shows?song=`

Returns a list of shows where a certain song was played.
Fuzzy finding - i.e. searching `werewolves` will return results
for the song `Werewolves of London`.

```bash
curl localhost:8080/shows?song=werewolves
```

**Response**:

```json
{
  "count": 12,
  "next": "/shows?limit=5&offset=5&song=werewolves",
  "previous": null,
  "results": [
    {
      "show_id": 1255,
      "date": "1978-04-19",
      "venue": "Veterans Memorial Auditorium",
      "city": "Columbus",
      "location": "OH",
      "notes": ""
    },
    {
      "show_id": 1254,
      "date": "1978-04-21",
      "venue": "Rupp Arena",
      "city": "Lexington",
      "location": "KY",
      "notes": ""
    },
    {
      "show_id": 1252,
      "date": "1978-04-24",
      "venue": "Horton Field House, Illinois State University",
      "city": "Normal",
      "location": "IL",
      "notes": "Dave's Picks Volume 7"
    },
    {
      "show_id": 1251,
      "date": "1978-05-05",
      "venue": "Thompson Arena, Dartmouth College",
      "city": "Hanover",
      "location": "NH",
      "notes": ""
    },
    {
      "show_id": 1248,
      "date": "1978-05-09",
      "venue": "Onondaga County War Memorial",
      "city": "Syracuse",
      "location": "NY",
      "notes": ""
    }
  ]
}
```

---

### `GET /shows?set_name=`

Returns a list of shows where a specific set was played. Valid `set_names` are:

- `set_1`
- `set_2`
- `set_3`
- `encore`
- `acoustic`
- `electric`

```bash
curl localhost:8080/shows?set_name=acoustic
```

**Response**:

```json
{
  "count": 62,
  "next": "/shows?limit=5&offset=5&set_name=acoustic",
  "previous": null,
  "results": [
    {
      "show_id": 1961,
      "date": "1969-12-26",
      "venue": "McFarlin Auditorium, Southern Methodist University",
      "city": "Dallas",
      "location": "TX",
      "notes": "Dave's Picks Volume 43"
    },
    {
      "show_id": 1694,
      "date": "1970-01-31",
      "venue": "The Warehouse",
      "city": "New Orleans",
      "location": "LA",
      "notes": "Show changed to mostly acoustic due to technical problems. Extended break between The Race Is On and Black Peter. Day of New Orleans bust."
    },
    {
      "show_id": 1753,
      "date": "1970-04-24",
      "venue": "Mammoth Gardens",
      "city": "Denver",
      "location": "CO",
      "notes": ""
    },
    {
      "show_id": 1750,
      "date": "1970-05-01",
      "venue": "Gymnasium, Alfred State College, SUNY",
      "city": "Alfred",
      "location": "NY",
      "notes": "There was a NRPS set between the acoustic and electric GD sets."
    },
    {
      "show_id": 1749,
      "date": "1970-05-02",
      "venue": "West Gym, Harpur College, SUNY",
      "city": "Binghamton",
      "location": "NY",
      "notes": "Dick's Picks Volume 8. There was a NRPS set between the acoustic and electric GD sets."
    }
  ]
}
```

---

### `GET /shows?venue=`

Returns a list of shows played at a specific venue.
Fuzzy finding. I.e. searching `creek` will return results for
the venue `Deer Creek Music Center`.

```bash
curl localhost:8080/shows?venue=creek
```

**Response**:

```json
{
  "count": 16,
  "next": "/shows?limit=5&offset=5&venue=creek",
  "previous": null,
  "results": [
    {
      "show_id": 32,
      "date": "1995-07-02",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN",
      "notes": ""
    },
    {
      "show_id": 75,
      "date": "1994-07-21",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN",
      "notes": ""
    },
    {
      "show_id": 76,
      "date": "1994-07-20",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN",
      "notes": ""
    },
    {
      "show_id": 77,
      "date": "1994-07-19",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN",
      "notes": ""
    },
    {
      "show_id": 188,
      "date": "1993-06-23",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN",
      "notes": ""
    }
  ]
}
```

---

### `GET /shows?has_notes=`

Returns a list of shows based on whether they include show notes.

```bash
curl localhost:8080/shows?has_notes=true
```

**Response**:

```json
{
  "count": 383,
  "next": "/shows?has_notes=true&limit=5&offset=5",
  "previous": null,
  "results": [
    {
      "show_id": 2274,
      "date": "1965-12-04",
      "venue": "Big Nig's House",
      "city": "San Jose",
      "location": "CA",
      "notes": "First appearance as The Grateful Dead. San Jose Acid Test."
    },
    {
      "show_id": 2273,
      "date": "1965-12-10",
      "venue": "Fillmore Auditorium",
      "city": "San Francisco",
      "location": "CA",
      "notes": "First show as The Grateful Dead. Mime Troupe Benefit."
    },
    {
      "show_id": 2275,
      "date": "1965-12-11",
      "venue": "The Big Beat",
      "city": "Palo Alto",
      "location": "CA",
      "notes": "Big Beat Acid Test"
    },
    {
      "show_id": 2276,
      "date": "1965-12-18",
      "venue": "Muir Beach Lodge",
      "city": "Muir Beach",
      "location": "CA",
      "notes": "Muir Beach Acid Test"
    },
    {
      "show_id": 2277,
      "date": "1966-01-07",
      "venue": "The Matrix",
      "city": "San Francisco",
      "location": "CA",
      "notes": "This setlist has never been confirmed and there are no recordings."
    }
  ]
}
```

---

### `/GET /shows?notes=`

Returns a list of shows filtered by whether the query is included in the notes.
Fuzzy finding.

```bash
curl localhost:8080/shows?notes=benefit
```

**Response**:

```json
{
  "count": 21,
  "next": "/shows?limit=5&notes=benefit&offset=5",
  "previous": null,
  "results": [
    {
      "show_id": 2273,
      "date": "1965-12-10",
      "venue": "Fillmore Auditorium",
      "city": "San Francisco",
      "location": "CA",
      "notes": "First show as The Grateful Dead. Mime Troupe Benefit."
    },
    {
      "show_id": 2278,
      "date": "1966-01-14",
      "venue": "Fillmore Auditorium",
      "city": "San Francisco",
      "location": "CA",
      "notes": "Mime Troupe Benefit"
    },
    {
      "show_id": 2223,
      "date": "1966-05-19",
      "venue": "Avalon Ballroom",
      "city": "San Francisco",
      "location": "CA",
      "notes": "Straight Theater Benefit"
    },
    {
      "show_id": 2293,
      "date": "1966-05-29",
      "venue": "California Hall",
      "city": "San Francisco",
      "location": "CA",
      "notes": "LEMAR benefit"
    },
    {
      "show_id": 2319,
      "date": "1966-09-11",
      "venue": "Fillmore Auditorium",
      "city": "San Francisco",
      "location": "CA",
      "notes": "Both/And jazz club benefit."
    }
  ]
}
```

---

### `/GET /shows?year=&month=&day=`

Returns a list of shows filtered by date parts.
I.e. "every show played in January 1968."

```bash
curl localhost:8080/shows?year=1968&month=1&day
```

**Response**:

```json
{
  "count": 122,
  "next": "/shows?limit=5&offset=5&year=1968&month=1&day=",
  "previous": null,
  "results": [
    {
      "show_id": 1995,
      "date": "1968-01-17",
      "venue": "Carousel Ballroom",
      "city": "San Francisco",
      "location": "CA",
      "notes": ""
    },
    {
      "show_id": 1994,
      "date": "1968-01-20",
      "venue": "Eureka Municipal Auditorium",
      "city": "Eureka",
      "location": "CA",
      "notes": ""
    },
    {
      "show_id": 2229,
      "date": "1968-01-26",
      "venue": "Eagles Auditorium",
      "city": "Seattle",
      "location": "WA",
      "notes": ""
    },
    {
      "show_id": 2272,
      "date": "1968-01-27",
      "venue": "Eagles Auditorium",
      "city": "Seattle",
      "location": "WA",
      "notes": ""
    },
    {
      "show_id": 2496,
      "date": "1968-01-29",
      "venue": "College Center Ballroom, Portland State College",
      "city": "Portland",
      "location": "OR",
      "notes": ""
    }
  ]
}
```

---

### `GET /shows?location=`

Returns a list of shows filtered by location (State/Country). Case-insensitive.
Use 2-letter state abbreviations. See a list of all valid locations at `/references/locations`.

```bash
curl localhost:8080/shows?location=CA
```

**Response**:

```json
{
  "count": 830,
  "next": "/shows?limit=5&location=ca&offset=5",
  "previous": null,
  "results": [
    {
      "show_id": 2274,
      "date": "1965-12-04",
      "venue": "Big Nig's House",
      "city": "San Jose",
      "location": "CA",
      "notes": "First appearance as The Grateful Dead. San Jose Acid Test."
    },
    {
      "show_id": 2273,
      "date": "1965-12-10",
      "venue": "Fillmore Auditorium",
      "city": "San Francisco",
      "location": "CA",
      "notes": "First show as The Grateful Dead. Mime Troupe Benefit."
    },
    {
      "show_id": 2275,
      "date": "1965-12-11",
      "venue": "The Big Beat",
      "city": "Palo Alto",
      "location": "CA",
      "notes": "Big Beat Acid Test"
    },
    {
      "show_id": 2276,
      "date": "1965-12-18",
      "venue": "Muir Beach Lodge",
      "city": "Muir Beach",
      "location": "CA",
      "notes": "Muir Beach Acid Test"
    },
    {
      "show_id": 2277,
      "date": "1966-01-07",
      "venue": "The Matrix",
      "city": "San Francisco",
      "location": "CA",
      "notes": "This setlist has never been confirmed and there are no recordings."
    }
  ]
}
```

---

### `GET /shows?year=&location=`

Returns a list of shows filtered by year and location (State/Country).
States use 2-letter abbreviations. See a list of all valid locations at
`/references/locations`.

```bash
curl localhost:8080/shows?year=1972&location=denmark
```

**Response**:

```json
{
  "count": 3,
  "next": null,
  "previous": null,
  "results": [
    {
      "show_id": 1539,
      "date": "1972-04-14",
      "venue": "Tivoli Concert Hall",
      "city": "Copenhagen",
      "location": "Denmark",
      "notes": ""
    },
    {
      "show_id": 1538,
      "date": "1972-04-16",
      "venue": "Aarhus University",
      "city": "Aarhus",
      "location": "Denmark",
      "notes": ""
    },
    {
      "show_id": 1537,
      "date": "1972-04-17",
      "venue": "Tivoli Concert Hall",
      "city": "Copenhagen",
      "location": "Denmark",
      "notes": ""
    }
  ]
}
```

---

### `GET /shows?city=`

Returns a list of shows filtered by city. See a list of all valid
cities at `/references/cities`.

```bash
curl localhost:8080/city=springfield
```

**Response**:

```json
{
  "count": 10,
  "next": "/shows?city=springfield&limit=5&offset=5",
  "previous": null,
  "results": [
    {
      "show_id": 1572,
      "date": "1972-10-02",
      "venue": "Springfield Civic Center Arena",
      "city": "Springfield",
      "location": "MA",
      "notes": ""
    },
    {
      "show_id": 1476,
      "date": "1973-03-28",
      "venue": "Springfield Civic Center Arena",
      "city": "Springfield",
      "location": "MA",
      "notes": "Dave's Picks Volume 16"
    },
    {
      "show_id": 1408,
      "date": "1974-06-30",
      "venue": "Springfield Civic Center Arena",
      "city": "Springfield",
      "location": "MA",
      "notes": "Phil and Ned Seastones between sets."
    },
    {
      "show_id": 1315,
      "date": "1977-04-23",
      "venue": "Springfield Civic Center Arena",
      "city": "Springfield",
      "location": "MA",
      "notes": ""
    },
    {
      "show_id": 1246,
      "date": "1978-05-11",
      "venue": "Springfield Civic Center Arena",
      "city": "Springfield",
      "location": "MA",
      "notes": "Dick's Picks Volume 25"
    }
  ]
}
```

---

### `GET /shows/random`

Returns a random single show object.

```bash
curl http://localhost:8080/shows/random
```

**Response**:

```json
{
  "show_id": 957,
  "date": "1982-11-26",
  "venue": "Bob Marley Performing Arts Center",
  "city": "Montego Bay",
  "location": "Jamaica",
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

---

## Songs

### `GET /songs/{name}`

Returns stats for a single song.

```bash
curl localhost:8080/songs/althea
```

**Response**:

```json
{
  "times_played": 271,
  "first_played": "1979-08-04",
  "last_played": "1995-07-08"
}
```

---

## `GET /songs`

| Parameter   | Description                                                                                   | Example                                   |
| ----------- | --------------------------------------------------------------------------------------------- | ----------------------------------------- |
| `sort`      | Sort order for results (e.g. `most_played`)                                                   | `/songs?sort=most_played`                 |
| `set_name`  | Restrict to songs played within a given set (set_1, set_2, set_3, encore, acoustic, electric) | `/songs?sort=most_played&set_name=encore` |
| `venue`     | Songs played at a given venue                                                                 | `/songs?venue=dream`                      |
| `played_lt` | Songs played fewer than N times                                                               | `/songs?played_lt=30`                     |

---

### `GET /songs?sort=most_played`

Returns a list of all songs sorted by number of times played.

```bash
curl localhost:8080/songs?sort=most_played
```

**Response**:

```json
{
  "count": 3306,
  "next": "/songs?limit=5&offset=5&sort=most_played",
  "previous": null,
  "results": [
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
    },
    {
      "song": "New Minglewood Blues",
      "times_played": 377
    },
    {
      "song": "Loser",
      "times_played": 338
    }
  ]
}
```

---

### `GET /songs?sort=most_played&set_name=`

Returns a filtered list of the most played songs in the given set name.
Valid set names are:

- `set_1`
- `set_2`
- `set_3`
- `encore`
- `acoustic`
- `electric`

```bash
curl localhost:8080/songs?sort=most_played&set_name=encore
```

**Response**:

```json
{
  "count": 155,
  "next": "/songs?limit=5&offset=5&set_name=encore&sort=most_played",
  "previous": null,
  "results": [
    {
      "song": "U.S. Blues",
      "times_played": 288
    },
    {
      "song": "Johnny B. Goode",
      "times_played": 133
    },
    {
      "song": "Brokedown Palace",
      "times_played": 132
    },
    {
      "song": "One More Saturday Night",
      "times_played": 124
    },
    {
      "song": "It's All Over Now, Baby Blue",
      "times_played": 116
    }
  ]
}
```

---

### `GET /songs?venue=`

Returns a filtered list of songs that were played at a specific venue.
Fuzzy finding works - `creek` will show results for `Deer Creek Music Center`.

```bash
curl localhost:8080/songs?venue=creek
```

**Response**:

```json
{
  "count": 119,
  "next": "/songs?limit=5&offset=5&venue=creek",
  "previous": null,
  "results": [
    {
      "song": "Althea",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN"
    },
    {
      "song": "Althea > The Promised Land",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN"
    },
    {
      "song": "Beat It On Down The Line",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN"
    },
    {
      "song": "Bertha > Greatest Story Ever Told",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN"
    },
    {
      "song": "Big Railroad Blues",
      "venue": "Deer Creek Music Center",
      "city": "Noblesville",
      "location": "IN"
    }
  ]
}
```

---

### `GET /songs?played_lt=`

Returns a filtered list of songs that were played less than the given query.

```bash
curl localhost:8080/songs?played_lt=30
```

**Response**:

```json
{
  "count": 3168,
  "next": "/songs?limit=5&offset=5&played_lt=30",
  "previous": null,
  "results": [
    {
      "song": "Dark Star > Saint Stephen > The Eleven > Turn On Your Lovelight",
      "times_played": 28
    },
    {
      "song": "Chinatown Shuffle",
      "times_played": 28
    },
    {
      "song": "New Speedway Boogie",
      "times_played": 28
    },
    {
      "song": "Sunrise",
      "times_played": 28
    },
    {
      "song": "Stella Blue",
      "times_played": 26
    }
  ]
}
```

---

## Stats

| Endpoint                    | Description                                                      |
| --------------------------- | ---------------------------------------------------------------- |
| `GET /stats/songs-per-city` | Returns unique song counts grouped by city                       |
| `GET /stats/songs`          | Returns a list of all individual songs and times played/set      |
| `GET /stats/venues`         | Returns a list of all venue locations and number of shows played |

---

### `/stats/songs-per-city`

Returns a list of cities and the number of unique songs, including
all `song > song > ...` variations, played there. I.e. `Truckin'` and
`Truckin' > The Other One` counts as 2 unique songs.

```bash
curl localhost:8080/stats/songs-per-city
```

**Response**:

```json
{
  "count": 280,
  "next": "/stats/songs-per-city?limit=5&offset=5",
  "previous": null,
  "results": [
    {
      "city": "San Francisco",
      "location": "CA",
      "unique_song_count": 531
    },
    {
      "city": "Oakland",
      "location": "CA",
      "unique_song_count": 438
    },
    {
      "city": "New York",
      "location": "NY",
      "unique_song_count": 435
    },
    {
      "city": "Philadelphia",
      "location": "PA",
      "unique_song_count": 287
    },
    {
      "city": "Boston",
      "location": "MA",
      "unique_song_count": 240
    }
  ]
}
```

---

### `/stats/songs`

Returns a list of all songs and the number of times the song was played per set.

```bash
curl localhost:8080/stats/songs
```

**Response**:

```json
[
  {
    "title": "(I Can't Get No) Satisfaction",
    "times_played": 31,
    "first_played": "1980-11-26T00:00:00Z",
    "last_played": "1994-08-01T00:00:00Z",
    "set_1": 0,
    "set_2_3": 4,
    "encore": 27,
    "acoustic": 0,
    "electric": 0
  },
  {
    "title": "(I'm A) Road Runner",
    "times_played": 2,
    "first_played": "1986-03-21T00:00:00Z",
    "last_played": "1986-03-31T00:00:00Z",
    "set_1": 2,
    "set_2_3": 0,
    "encore": 0,
    "acoustic": 0,
    "electric": 0
  },
  {
    "title": "A Voice From On High",
    "times_played": 4,
    "first_played": "1970-05-15T00:00:00Z",
    "last_played": "1970-08-05T00:00:00Z",
    "set_1": 0,
    "set_2_3": 0,
    "encore": 0,
    "acoustic": 4,
    "electric": 0
  },
  etc...
]
```

---

### `/stats/venues`

Returns a list of all venues and the number of shows played at each venue.

```bash
curl localhost:8080/stats/venues
```

**Response**:

```json
[
  {
    "city": "Anchorage",
    "location": "AK",
    "venue": "West High Auditorium",
    "shows_played": 3
  },
  {
    "city": "Birmingham",
    "location": "AL",
    "venue": "Birmingham-Jefferson Civic Center Coliseum",
    "shows_played": 2
  },
  {
    "city": "Birmingham",
    "location": "AL",
    "venue": "Boutwell Auditorium",
    "shows_played": 2
  },
  {
    "city": "Tuscaloosa",
    "location": "AL",
    "venue": "Memorial Coliseum, University Of Alabama",
    "shows_played": 1
  },
  etc...
]
```
