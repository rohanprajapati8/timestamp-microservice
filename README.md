# Timestamp Microservice

My solution to the freeCodeCamp **Back-End Development and APIs** certification project
[Build a Timestamp Microservice](https://www.freecodecamp.org/learn/back-end-development-and-apis-v9/lab-timestamp-microservice/lab-timestamp-microservice).

An Express 5 API on port `8000` that turns a date string or a Unix timestamp (in milliseconds) into a JSON object with `unix` and `utc` keys.

| Request | Response |
| --- | --- |
| `GET /api/2015-12-25` | `{"unix":1451001600000,"utc":"Fri, 25 Dec 2015 00:00:00 GMT"}` |
| `GET /api/1451001600000` | `{"unix":1451001600000,"utc":"Fri, 25 Dec 2015 00:00:00 GMT"}` |
| `GET /api/05 October 2011` | `{"unix":1317772800000,"utc":"Wed, 05 Oct 2011 00:00:00 GMT"}` |
| `GET /api` | the current time |
| `GET /api/this-is-not-a-date` | `{"error":"Invalid Date"}` |

The server sets `TZ=UTC`, so date strings without a time zone (such as `05 October 2011`) are read as UTC on any machine.

## Run it

```bash
npm install
npm start
```

Then open http://localhost:8000.

## How it was built

Built with the freeCodeCamp course runner (Local Setup, `freeCodeCamp/back-end-development-and-apis`); all project tests pass.
