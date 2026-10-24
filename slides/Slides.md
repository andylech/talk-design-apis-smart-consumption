---
marp: true
theme: custom
size: 16:9
footer: 'Andy Lech - Designing APIs for Smart Data Consumption'
paginate: true
---

<!-- Title -->

<!-- _footer: "" -->
<!-- _paginate: skip -->

<!-- _class: talk_title invert -->

# Designing APIs for Smart Data Consumption

<br />

## Andy Lech

<!--

 Browse:

 [Orlando Code Camp](https://www.orlandocodecamp.com/)

 [Futurama Sample API](https://www.sampleapis.com/api-list/futurama)

 [Futurama API Summary](./api/Futurama/futurama-api.html)

-->

---

<!-- Sponsors -->

<!-- _footer: "" -->
<!-- _paginate: skip -->

![height:640px](./images/conferences/TechBash-2026-Sponsors-1920x1080.png)

---

<!-- Orlando Code Camp -->

<!-- _footer: "" -->
<!-- _paginate: skip -->

![height:460px](./images/conferences/Orlando-Code%20Camp-2027-Early-Spring-1920x840.png)

Sanford / Lake Mary Campus, Sanford, FL
[https://www.orlandocodecamp.com/](https://www.orlandocodecamp.com/)

---

<!-- Topics -->

<!-- _class: talk_topics -->

## Topics

+ Data usage in web versus mobile
+ Sample API endpoints
+ Sample app consumption
+ Reducing API calls
+ Trimming API payloads
+ Context for error states
+ Final thoughts
+ Questions

---

<!-- Section 1 -->

<!-- _class: section_title -->

## Part 1

### Imagine your house was an app ...

---

<!-- Data Production, Consumption, and Storage -->

<!-- _class: details -->

### Perspectives on Data

<div class="columns-three">

<div class="column">

![width:360px](./images/houses/isometric-house-profile-concept/17395.jpg)

</div>

<div class="column">

![width:270px](./images/houses/plumbing-problems-solution-isometric-infographic-poster/17767.jpg)

</div>

<div class="column">

![width:360px](./images/houses/smart-home-energy-generation-isometric-poster/16696.jpg)

</div>

</div>

<div class="columns-three">

<div class="column">

#### User

</div>

<div class="column">

#### Web Site

</div>

<div class="column">

#### Mobile App

</div>

</div>

<div class="attribution">
    <a href="https://www.magnific.com/author/macrovector">
    Images by macrovector</a> on Magnific
</div>

---

<!-- House - User -->

<!-- _class: details -->

![bg right:55%](./images/houses/isometric-house-profile-concept/17395.jpg)

<div>

### Energy - User

##### *[Web Site or Mobile App]*

- Energy Consumption
  - Just Works
- Energy Production
  - Somebody Else's Problem
- Resiliency
  - Generator (Maybe?)
- <b>Focus</b>
  - <b>Living My Best Life</b>

</div>

<div class="attribution">
    <a href="https://www.magnific.com/free-vector/isometric-house-profile-concept_4278104.htm">
    Image by macrovector</a> on Magnific
</div>

---

<!-- House - Grid -->

<!-- _class: details -->

![bg right:42%](./images/houses/plumbing-problems-solution-isometric-infographic-poster/17767.jpg)

<div>

### Energy - Power Grid

##### *[Web Site]*

- User Consumption
  - Always
- Grid Production
  - Our Problem
- Resiliency
  - Our Backups Have Backups (Hopefully)
- <b>Focus</b>
  - <b>Keeping the Lights On (Literally)</b>

</div>

<div class="attribution">
    <a href="https://www.magnific.com/free-vector/plumbing-problems-solution-isometric-infographic-poster_4283915.htm">
    Image by macrovector</a> on Magnific
    <br />
    <i>[Equivalent energy image not found]</i>
</div>

---

<!-- House - Solar -->

<!-- _class: details -->

![bg right:48%](./images/houses/smart-home-energy-generation-isometric-poster/16696.jpg)

<div>

### Energy - Solar/Wind

###### *[Mobile App]*

- Energy Production
  - Local
- Grid Consumption
  - Backup
- Grid Production
  - Their Problem
- Resiliency
  - Battery, Power Grid
- <b>Focus</b>
  - <b>Smartly Using and Storing Energy</b>

</div>

<div class="attribution">
    <a href="https://www.magnific.com/free-vector/smart-home-energy-generation-isometric-poster_4188550.htm">
    Image by macrovector</a> on Magnific
</div>

---

<!-- Section 2 -->

<!-- _class: section_title -->

## Part 2

<br />

<!-- "Welcome to the World of Tomorrow" -->
![width:480px](./images/media/welcome-to-the-world-of-tomorrow.webp)
<!-- Source: https://www.reddit.com/r/futurama/comments/1q0rmvv/happy_new_year/ -->

<!-- TODO Fix footer shrinking on section_title page -->

---

### Futurama API

![width:480px](./images/samples/Futurama-Sample-API.png)

[https://www.sampleapis.com/api-list/futurama](https://www.sampleapis.com/api-list/futurama)

---

### Futurama API - Endpoints

<!-- NOTE: Browse futurama-api.md -->

| Resource | Method | Endpoint | Description |
| --- | --- | --- | --- |
| Show Info | `GET` | [`/info`](https://api.sampleapis.com/futurama/info) | Synopsis, years aired, and creators |
| Characters | `GET` | [`/characters`](https://api.sampleapis.com/futurama/characters) | Character names, images, species, occupations, and sayings |
| Cast | `GET` | [`/cast`](https://api.sampleapis.com/futurama/cast) | Voice cast names, birth dates, and biographies |
| Episodes | `GET` | [`/episodes`](https://api.sampleapis.com/futurama/episodes) | Episode numbers, titles, writers, air dates, and descriptions |
| Questions | `GET` | [`/questions`](https://api.sampleapis.com/futurama/questions) | Trivia questions, possible answers, and correct answers |
| Inventory | `GET` | [`/inventory`](https://api.sampleapis.com/futurama/inventory) | Fictional products, categories, prices, and stock |

<div class="attribution">
    Documentation <a href="../api/Futurama/futurama-api.html">
    ../api/Futurama/futurama-api.html</a> generated by GitHub Copilot
</div>

---

### Futurama API - Swagger

<div class="attribution">
    Swagger <a href="http://localhost:5500/api/Futurama/swagger/swagger.html">
    ../api/Futurama/swagger/swagger.html</a> generated by GitHub Copilot
</div>

<!-- NOTE: Browse to swagger.html in Live Server -->

---

<!-- Section 3 Title -->

<!-- _class: section_title -->

## Part 3

### Less Data Usage

---

![height:600px](../api/Futurama/diagrams/planet-express-mobile-mockups-iPhone.png)

---

![height:600px](../api/Futurama/diagrams/futurama-api-database.png)

---

![height:600px](../api/Futurama/diagrams/planet-express-mobile-mockups-iPhone+Data-Sources.png)

---

### A New Payload - Part 1

<style scoped>
pre {
  font-size: 13px;
}
</style>

```json
{
  "profileId": "philip-j-fry",
  "character": {
    "name": {
      "first": "Philip",
      "middle": "Jay",
      "last": "Fry"
    },
    "images": {
      "head-shot": "",
      "main": "https://upload.wikimedia.org/wikipedia/en/2/28/Philip_Fry.png"
    },
    "gender": "Male",
    "species": "Human",
    "homePlanet": "Earth",
    "occupation": "Intergalactic Delivery Boy",
    "sayings": [
      "Shut up and take my money!", "I'm walking on sunshine, woah oh oooh", "I'll be whatever I wanna do."
    ],
    "id": 1,
    "age": "25"
  },
  "cast": {
    "name": "Billy West",
    "born": "04/16/1954",
    "died": "",
    "bio": {
      "text": "",
      "url": "https://www.imdb.com/name/nm0921942/"
    },
    "id": 1
  },
  ...
}
```

</div>

<br />

---

### A New Payload - Part 2

<style scoped>
pre {
  font-size: 13px;
}
</style>

```json
{
  ...
  "episodes": [
    {
      "number": "1 - 1",
      "title": "Space Pilot 3000",
      "writers": "D.X. Cohen, M. Groening",
      "originalAirDate": "March 28, 1999",
      "desc": "A pizza delivery boy named Philip J. Fry accidentally stumbles into a cryogenic tube on December 31, 1999 and awakens on New Year's Eve in the year 2999, where he meets Leela, Bender, and Professor Farnsworth.",
      "id": 1
    }
  ],
  ...
}
```

---

### A New Payload - Part 3

<style scoped>
pre {
  font-size: 18px;
}
</style>

```json
{
  ...
  "questions": [
    {
      "id": 6,
      "question": "How did Fry meet Bender in the first episode?",
      "possibleAnswers": [
        "Bar",
        "Suicide Booth",
        "Street",
        "Shop",
        "Looking for jobs"
      ],
      "correctAnswer": "Suicide Booth"
    }
  ]
}
```

---

<!-- Section 4 Title -->

<!-- _class: section_title -->

## Part 4

### Fewer and Cleaner Calls

---

<!-- Mobile Architecture - Solution -->

<!-- _class: details -->

### Mobile Architecture - Solution

<br />

![width:1100px](./images/architecture/mobile-real-world-solution.drawio.svg)

---

<!-- API Design - Login -->

#### API Design - Local Cache

<div class="detail-summary">

- Tokens are often created on login, cached locally, and renewed in the background

- Apps often store the most recent token in fast secure platform-level key:value cache

- If a valid token exists on launch, the app can skip directly to a home page

</div>

<br />

<div class="columns-two" style="padding: 0px 0px;">

<div>

![height:360px](./images/screenshots/Amazon-Login-Page.png)

</div>

<div>

![height:360px](./images/screenshots/Amazon-Home-Page.png)

</div>

---

<!-- _class: details -->

<style scoped>
pre {
  font-size: 22px;
}
</style>

### Client-side Caching

```csharp
// Store an object
var user = new User { Name = "John", Email = "john@example.com" };
await CacheDatabase.UserAccount.InsertObject("current_user", user);

// Retrieve an object
var cachedUser =
  await CacheDatabase.UserAccount.GetObject<User>("current_user");

// Store with expiration
await CacheDatabase.LocalMachine.InsertObject("temp_data",
  someData, DateTimeOffset.Now.AddHours(1));

// Get or fetch pattern
var data =
  await CacheDatabase.LocalMachine.GetOrFetchObject("api_data",
    async () => await httpClient.GetFromJsonAsync<ApiResponse>(
      "https://api.example.com/data"));
```

---

<!-- Section 5 - Problem Details -->

<!-- _class: section_title -->

## Part 5

* ### There is another way ...

---

<!-- Problem Details - Description -->

<!-- _class: details -->

<div class="columns-two">

<div>

### Problem Details

#### *Pros*

- Extensible JSON object
- Provides context to status code
- Can report errors or warnings
- Supported in .NET without ASP.NET
- Returned by Refit's ApiException

#### *Cons*

- Buggy return type in ASP.NET
- .NET implementations follow JSON

</div>

<div>

```json
# NOTE: '\' line wrapping per RFC 8792
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "An RFC 7807 problem object",
  "type": "object",
  "properties": {
    "type": {
      "type": "string",
      "format": "uri-reference",
      "description": "A URI reference that identifies the problem type."
    },
    "title": {
      "type": "string",
      "description": "A short, human-readable summary of the problem type."
    },
    "status": {
      "type": "integer",
      "description": "The HTTP status code generated by the origin server \
for this occurrence of the problem.",
      "minimum": 100,
      "maximum": 599
    },
    "detail": {
      "type": "string",
      "description": "A human-readable explanation specific to this occurrence \
of the problem."
    },
    "instance": {
      "type": "string",
      "format": "uri-reference",
      "description": "A URI reference that identifies the specific occurrence \
of the problem. It may or may not yield further information if dereferenced."
    }
  }
}
```

</div>

</div>

###### Source: IETF RFC 9457 - Problem Details for HTTP APIs [www.rfc-editor.org/rfc/rfc9457.html](https://www.rfc-editor.org/rfc/rfc9457.html)

---

<!-- Problem Details - Logic Failure Example -->

<!-- _class: details -->

### Logic Failure Example

<div class="columns-two">

<div>

```json
POST /purchase HTTP/1.1
Host: store.example.com
Content-Type: application/json
Accept: application/json, application/problem+json

{
  "item": 123456,
  "quantity": 2
}
```

</div>

<div>

```json
HTTP/1.1 403 Forbidden
Content-Type: application/problem+json
Content-Language: en

{
 "type": "https://example.com/probs/out-of-credit",
 "title": "You do not have enough credit.",
 "detail": "Your current balance is 30, but that costs 50.",
 "instance": "/account/12345/msgs/abc",
 "balance": 30,
 "accounts": ["/account/12345",
              "/account/67890"]
}
```

</div>

</div>

---

<!-- Problem Details - Logic Failure Example -->

<!-- _class: details -->

### Validation Failure Example

<div class="columns-two">

<div>

```json
POST /details HTTP/1.1
Host: account.example.com
Content-Type: application/json
Accept: application/json, application/problem+json

{
  "age": 42.3,
  "profile": {
    "color": "yellow"
  }
}
```

</div>

<div>

```json
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json
Content-Language: en

{
 "type": "https://example.net/validation-error",
 "title": "Your request is not valid.",
 "errors": [
             {
               "detail": "must be a positive integer",
               "pointer": "#/age"
             },
             {
               "detail": "must be 'green', 'red' or 'blue'",
               "pointer": "#/profile/color"
             }
          ]
}
```

</div>

</div>

---

<!-- Section 6 - Final Thoughts -->

<!-- _class: section_title -->

## Part 6

* ### Final thoughts

---

<!-- Web Sites and Mobile Apps - Architecture -->

<!-- _class: details -->

### Web and Mobile - Two Paths to Data

![width:800px](./images/architecture/website-traditional-high-level.drawio.svg)
![width:800px](./images/architecture/mobile-apps-high-level.drawio.svg)

---

<!-- API Design - Conference - Schedule -->

<!-- _class: details -->

#### API Design - Conference - Schedule

<br />

<div class="columns-two" style="padding: 40px 0px;">

<div>

##### *Requirements*

- Everybody gets the same schedule
- The schedule changes infrequently
- When the schedule does change, it often involves multiple sessions
- Event Wi-Fi is notoriously fickle

<br />

##### *Solution*

* Send whole schedule w/o redundant data but time-gated and cached (check for status code `304-Not Modified`)

</div>

<div>

![height:400px](./images/api-design-conference-schedule.drawio.svg)

</div>

---

<!-- API Design - Conference - Itinerary -->

<br />

<!-- _class: details -->

#### API Design - Conference - Itinerary

<div class="columns-two" style="padding: 40px 0px;">

<div>

##### *Requirements*

- Everybody gets the same schedule
- Attendee adds sessions to itinerary
- Attendee shares their itinerary
- Event Wi-Fi is still fickle

<br />

##### *Solution*

* Send itinerary as updated when network is available, managing sync

</div>

<div>

![height:400px](./images/api-design-conference-itinerary.drawio.svg)

</div>

---

<!-- API Design - Conference - Announcements -->

<br />

<!-- _class: details -->

#### API Design - Conference - Announcements

<div class="columns-two" style="padding: 30px 0px;">

<div>

##### *Requirements*

- Everybody gets the same schedule
- Everybody needs to get the same announcements
- Event Wi-Fi is more fickle now that everybody is checking their phones

<br />

##### *Solution*

* Use a highly-available service
* Poll API or wait for real-time data
* Or hope Slack, Twitter, etc. are up

</div>

<div>

![height:400px](./images/api-design-conference-announcements.drawio.svg)

</div>

---

<!-- _footer: "" -->
<!-- _paginate: skip -->

<!-- Section 7 - Questions? -->

<!-- _class: section_title -->

## Part 7

### Questions?
