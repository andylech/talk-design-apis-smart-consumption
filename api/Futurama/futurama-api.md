# Futurama API

![Futurama TV show logo](assets/futurama-logo.svg)

Free sample data from [Sample APIs](https://sampleapis.com/api-list/futurama). No API key or authentication is required.

**Base URL:** `https://api.sampleapis.com/futurama`

## Endpoints

| Resource | Method | Endpoint | Description |
|---|---|---|---|
| Show information | `GET` | [`/info`](https://api.sampleapis.com/futurama/info) | Synopsis, years aired, and creators |
| Characters | `GET` | [`/characters`](https://api.sampleapis.com/futurama/characters) | Character names, images, species, occupations, and sayings |
| Cast | `GET` | [`/cast`](https://api.sampleapis.com/futurama/cast) | Voice cast names, birth dates, and biographies |
| Episodes | `GET` | [`/episodes`](https://api.sampleapis.com/futurama/episodes) | Episode numbers, titles, writers, air dates, and descriptions |
| Questions | `GET` | [`/questions`](https://api.sampleapis.com/futurama/questions) | Trivia questions, possible answers, and correct answers |
| Inventory | `GET` | [`/inventory`](https://api.sampleapis.com/futurama/inventory) | Fictional products, categories, prices, and stock |

## Data by endpoint

All collection endpoints return a JSON array. The record counts below reflect the live API at the time this reference was prepared and may change when Sample APIs updates or resets its data.

### `/info`

Returns one record containing general information about the TV series.

| Field | Type | Contents |
|---|---|---|
| `synopsis` | string | A plot summary introducing Fry, Leela, Bender, Professor Farnsworth, and the Planet Express crew |
| `yearsAired` | string | The original run represented as a year range |
| `creators` | array | Creator objects containing a `name` and an external `url` |
| `id` | number | Unique record identifier |

**Current records:** 1

### `/characters`

Returns character profiles for major, recurring, and supporting characters.

| Field | Type | Contents |
|---|---|---|
| `name` | object | The character's `first`, `middle`, and `last` names; some parts may be empty |
| `images` | object | `head-shot` and `main` image URLs; an image value may be empty |
| `gender` | string | Character gender |
| `species` | string | Species, such as human, robot, alien, or mutant |
| `homePlanet` | string | Home planet or place of origin |
| `occupation` | string | Job, role, or primary occupation |
| `sayings` | array | Notable quotes associated with the character |
| `age` | string or number | Character age when supplied; not every record includes it |
| `id` | number | Unique character identifier |

**Current records:** 69

### `/cast`

Returns biographical information about the show's voice cast.

| Field | Type | Contents |
|---|---|---|
| `name` | string | Performer name |
| `born` | string | Birth date |
| `died` | string | Death date, or an empty value when not applicable |
| `bio` | object | A biography `text` value and an external biography `url`; text may be empty |
| `id` | number | Unique cast-member identifier |

**Current records:** 15

### `/episodes`

Returns an episode guide ordered by the API's episode identifiers.

| Field | Type | Contents |
|---|---|---|
| `number` | string | Season and episode numbering in a value such as `"1 - 1"` |
| `title` | string | Episode title |
| `writers` | string | Credited writer or writers |
| `originalAirDate` | string | Original broadcast date |
| `desc` | string | Episode plot summary |
| `id` | number | Unique episode identifier |

**Current records:** 128

### `/questions`

Returns multiple-choice Futurama trivia questions.

| Field | Type | Contents |
|---|---|---|
| `question` | string | Trivia question text |
| `possibleAnswers` | array | Candidate answer strings |
| `correctAnswer` | string | The correct answer, matching one of the candidates |
| `id` | number | Unique question identifier |

**Current records:** 92

### `/inventory`

Returns fictional products and merchandise from the Futurama universe.

| Field | Type | Contents |
|---|---|---|
| `title` | string | Product name |
| `category` | string | Product grouping, such as pest control |
| `description` | string | Product description |
| `slogan` | string | Advertising slogan; may be empty |
| `price` | number | Product price |
| `stock` | number | Available inventory quantity |
| `id` | number | Unique product identifier |

**Current records:** 31

## Common request patterns

Each resource supports collection and item requests:

```text
GET https://api.sampleapis.com/futurama/{resource}
GET https://api.sampleapis.com/futurama/{resource}/{id}
```

Example:

```text
GET https://api.sampleapis.com/futurama/characters/1
```

Fields can be filtered with query parameters, including nested fields:

```text
GET https://api.sampleapis.com/futurama/characters?name.first=Bender
```

Sample APIs also supports `POST`, `PUT`, `PATCH`, and `DELETE` on its resource endpoints. Changes are temporary because the service regularly resets its data.

## Sources

- [Sample APIs Futurama catalog](https://sampleapis.com/api-list/futurama)
- [Sample APIs repository](https://github.com/jermbo/SampleAPIs)
- [Futurama on Wikipedia](https://en.wikipedia.org/wiki/Futurama)
- [Futurama logo file on Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Futurama_1999_logo.svg)

The Futurama logo is sourced from the media used by Wikipedia and is available under the licensing terms shown on its Wikimedia Commons file page.
