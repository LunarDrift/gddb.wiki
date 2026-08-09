# deadabase API Reference

~~**Base URL**: https://deadabase.onrender.com~~

~~Replace the example `localhost:8080` with the base URL~~ unless you've cloned the repo and are hosting the API server locally.

Only available via local hosting, sorry!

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
      "songs": [
        "(I Can't Get No) Satisfaction > It's All Over Now, Baby Blue"
      ]
    }
  ],
  "footnotes": {}
}
```

---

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

### `GET /shows`

Returns a filtered list of shows.
Note: this is a summary shape - no `sets` included. Fetch the individual show by its ID (`GET /shows/{id}`) for the full setlist.

| Parameter | Type | Description | Example |
|---|---|---|---|
| `start_date` / `end_date` | string | Shows within a date range | `start_date=1970-01-01&end_date=1970-01-31` |
| `song` | string | Shows where this song was played | `song=althea` |
| `set_name` | string | Shows containing a given set (e.g. acoustic, encore) | `set_name=acoustic` |
| `venue` | string | Shows at a venue matching this name | `venue=fillmore` |
| `has_notes` | bool | Shows that have notes attached | `has_notes=true` `has_notes=false` |
| `year` | int | Shows from a given year | `year=1973` |
| `location` | string | Shows in a given state or country. States should be standard 2 letter abbreviations. **Case-insensitive** | `location=NY`  `location=england`|
| `city` | string | Shows from a given city | `city=reno` |

---

#### `GET /shows?start_date=&end_date=`

```bash
curl 'http://localhost:8080/shows?start_date=1970-01-01&end_date=1970-01-31'
```

**Response**

```json
[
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
    "show_id": 2253,
    "date": "1970-01-03",
    "venue": "Fillmore East",
    "city": "New York",
    "location": "NY",
    "notes": "Dave's Picks Volume 30 bonus tracks"
  },
  ...
]
```

---

#### `GET /shows?song=`

```bash
curl 'http://localhost:8080/shows?song=werewolves'
```

**Response**

```json
[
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
  ...
]
```

---

### `GET /shows?set_name=`

```bash
curl 'http://localhost:8080/shows?set_name=acoustic'
```

**Response**

```json
[
  {
    "show_id": 1961,
    "date": "1969-12-26",
    "venue": "McFarlin Auditorium, Southern Methodist University",
    "city": "Dallas",
    "location": "TX",
    "notes": "Dave's Picks Volume 43"
  },
  {
    "show_id": 1011,
    "date": "1981-05-22",
    "venue": "Warfield Theatre",
    "city": "San Francisco",
    "location": "CA",
    "notes": "A benefit supporting Nuclear Disarmament. John Kahn on Upright Bass. Phil was absent."
  },
  {
    "show_id": 1055,
    "date": "1981-10-16",
    "venue": "Melkweg",
    "city": "Amsterdam",
    "location": "Netherlands",
    "notes": ""
  },
  {
    "show_id": 1044,
    "date": "1981-12-12",
    "venue": "Fiesta Hall, County Fairgrounds",
    "city": "San Mateo",
    "location": "CA",
    "notes": "Dance for Disarmament. Acoustic set with Joan Baez. Brent was absent."
  },
  {
    "show_id": 1039,
    "date": "1981-12-31",
    "venue": "Oakland Civic Auditorium",
    "city": "Oakland",
    "location": "CA",
    "notes": "The acoustic set started with Joan Baez solo. The songs listed here included the full band."
  },
  ...
]
```

---

#### `GET /shows?venue=`

```bash
curl 'http://localhost:8080/shows?venue=dream'
```

**Response**

```json
[
  {
    "show_id": 1868,
    "date": "1969-02-22",
    "venue": "Dream Bowl",
    "city": "Vallejo",
    "location": "CA",
    "notes": ""
  },
  {
    "show_id": 1869,
    "date": "1969-02-21",
    "venue": "Dream Bowl",
    "city": "Vallejo",
    "location": "CA",
    "notes": "This may be the second of two sets"
  }
]
```

---

#### `GET /shows?has_notes=`

```bash
curl 'http://localhost:8080/shows?has_notes=true'
```

**Response**

```json
[
  {
    "show_id": 1869,
    "date": "1969-02-21",
    "venue": "Dream Bowl",
    "city": "Vallejo",
    "location": "CA",
    "notes": "This may be the second of two sets"
  },
  {
    "show_id": 1867,
    "date": "1969-02-27",
    "venue": "Fillmore West",
    "city": "San Francisco",
    "location": "CA",
    "notes": "Fillmore West 1969: Complete Recordings"
  },
  {
    "show_id": 1866,
    "date": "1969-02-28",
    "venue": "Fillmore West",
    "city": "San Francisco",
    "location": "CA",
    "notes": "Fillmore West 1969: Complete Recordings"
  },
  ...
]
```

---

#### `/GET /shows?year=`

```bash
curl 'http://localhost:8080/shows?year=1965'
```

**Response**

```json
[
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
  }
]
```

---

#### `GET /shows?location=`

```bash
curl 'http://localhost:8080/shows?location=NM'
```

**Response**

```json
[
  {
    "show_id": 1680,
    "date": "1971-11-17",
    "venue": "Albuquerque Civic Auditorium",
    "city": "Albuquerque",
    "location": "NM",
    "notes": "Pigpen was absent. Dave's Picks Volume 26."
  },
  {
    "show_id": 1360,
    "date": "1977-10-07",
    "venue": "University Arena, University Of New Mexico",
    "city": "Albuquerque",
    "location": "NM",
    "notes": ""
  },
  {
    "show_id": 958,
    "date": "1982-10-17",
    "venue": "Downs at Santa Fe",
    "city": "Santa Fe",
    "location": "NM",
    "notes": ""
  },
  {
    "show_id": 871,
    "date": "1983-09-10",
    "venue": "Downs at Santa Fe",
    "city": "Santa Fe",
    "location": "NM",
    "notes": ""
  },
  {
    "show_id": 870,
    "date": "1983-09-11",
    "venue": "Downs at Santa Fe",
    "city": "Santa Fe",
    "location": "NM",
    "notes": "Dave's Picks Volume 52"
  }
]
```

---

#### `GET /shows?year=&location=`

```bash
curl "http://localhost:8080/shows?year=1972&location=denmark"
```

**Response**

```json
[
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
```
#### `GET /shows?city=`

```bash
curl "http://localhost:8080/city=reno"
```

**Response**

```json
[
  {
    "show_id": 1422,
    "date": "1974-05-12",
    "venue": "Mackay Stadium, University Of Nevada",
    "city": "Reno",
    "location": "NV",
    "notes": ""
  },
  {
    "show_id": 928,
    "date": "1982-03-13",
    "venue": "Centennial Coliseum",
    "city": "Reno",
    "location": "NV",
    "notes": ""
  }
]
```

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

---

### `GET /songs`

Returns a filtered/sorted list of songs. Query parameters split into **filters** (narrow the result set) and **directives** (change how results are sorted).

| Parameter | Kind | Description | Example |
|---|---|---|---|
| `sort` | directive | Sort order for results (e.g. `most_played`) | `sort=most_played` |
| `set_name` | filter | Restrict to songs played within a given set (set_1, set_2, set_3, encore, acoustic, electric) | `set_name=encore` |
| `venue` | filter | Songs played at a given venue | `venue=dream` |
| `played_lt` | filter | Songs played fewer than N times | `played_lt=30` |


---

#### `GET /songs?sort=most_played`

```bash
curl 'http://localhost:8080/songs?sort=most_played'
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
  },
  {
    "song": "New Minglewood Blues",
    "times_played": 377
  },
  ...
]
```

---

#### `GET /songs?sort=most_played&set_name=encore`

```bash
curl 'http://localhost:8080/songs?sort=most_played&set_name=encore'
```

**Response**

```json
[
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
  ...
]
```

---

#### `GET /songs?venue=dream`

```bash
curl 'http://localhost:8080/songs?venue=dream'
```

**Response**

```json
[
  {
    "song": "Dark Star > Saint Stephen > The Eleven > Turn On Your Lovelight",
    "venue": "Dream Bowl",
    "city": "Vallejo",
    "location": "CA"
  },
  {
    "song": "Doin' That Rag",
    "venue": "Dream Bowl",
    "city": "Vallejo",
    "location": "CA"
  },
  {
    "song": "Doin' That Rag > Saint Stephen > The Eleven > Turn On Your Lovelight",
    "venue": "Dream Bowl",
    "city": "Vallejo",
    "location": "CA"
  },
  {
    "song": "Dupree's Diamond Blues > Mountains Of The Moon > Dark Star > Cryptical Envelopment > The Other One > Cryptical Envelopment > Death Don't Have No Mercy",
    "venue": "Dream Bowl",
    "city": "Vallejo",
    "location": "CA"
  },
  {
    "song": "Good Morning Little Schoolgirl",
    "venue": "Dream Bowl",
    "city": "Vallejo",
    "location": "CA"
  },
  {
    "song": "Morning Dew",
    "venue": "Dream Bowl",
    "city": "Vallejo",
    "location": "CA"
  }
]
```

---

#### `GET /songs?played_lt=30`

```bash
curl "http://localhost:8080/songs?played_lt=30"
```

**Response**

```json
[
  {
    "song": "New Speedway Boogie",
    "times_played": 28
  },
  {
    "song": "Dark Star > Saint Stephen > The Eleven > Turn On Your Lovelight",
    "times_played": 28
  },
  {
    "song": "Sunrise",
    "times_played": 28
  },
  {
    "song": "Chinatown Shuffle",
    "times_played": 28
  },
  ...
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
  ...
]
```
