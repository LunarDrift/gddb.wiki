# Getting Started

## Overview

deadabase is a REST API for querying Grateful Dead live show data - shows, setlists, songs, venues, and related stats. Currently only available by hosting it locally.

## Base URL
https://deadabase.onrender.com

## Requests

- All endpoints are `GET` only - this API is read-only.
- No authentication is required.
- Query parameters are used for filtering and sorting collection endpoints (`/shows`, `/songs`); path parameters are used for looking up a single resource (`/shows/{id}`, `/shows/{date}`, `/songs/{name}`).

## Responses

- All responses are returned as JSON.
- Successful responses return `200 OK` with the requested resource or list of resources.
- A resource that can't be found returns `404 Not Found`.
- Malformed or unsupported query parameters return `400 Bad Request`.

Response shape depends on the endpoint - a single-resource lookup returns an object, a collection endpoint returns an array. See the [API Reference](API-Reference) for the exact shape of each.

## Example Request

```bash
curl https://deadabase.onrender.com/shows/756
```

**Example Response**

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
        "Dupree's Diamond Blues"
      ]
    }
  ],
  "footnotes": {}
}
```

## Where to Go Next

See the [API Reference](API-Reference) for the full list of endpoints, query parameters, and example `curl` calls.
