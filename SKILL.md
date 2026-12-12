# EventRadar - Application guide

Tinder-style local community event board. Submit events, browse the shared deck,
like or pass, and optionally scan flyers with Gemini vision. The receiver is a
single Express app with a dual-mode store. No auth, demo rate limits only.

## What this skill does

- Lists events newest first, with optional area and category filters.
- Creates a validated event and returns it with a generated ID.
- Records likes and passes on a stable event ID.
- Reads a flyer image with Gemini when a key is configured.
- Reports the active store and AI mode through `GET /api/health`.

## Local usage

```bash
npm install
npm start
```

Default port: 3015, or the first free port in 3015-3099. Express.js backend.
Existing package manifest declares ISC; licensing terms are unchanged.

Copy `.env.example` to `.env` to override defaults:

| Variable | Effect |
| --- | --- |
| `GEMINI_API_KEY` | Optional. Enables flyer vision; without it the endpoint returns 503 |
| `SUPABASE_URL` + `SUPABASE_SERVICE_ROLE_KEY` | When both are set, persist to the `radar_events` table; otherwise use `data/events.json` |
| `PORT` | Preferred port (default 3015) |
| `CORS_ORIGINS` | Comma-separated allowed origins |

## Modes

- `ai`: `GEMINI_API_KEY` is set. Flyer vision can extract event fields.
- `no-key`: no key. Events still work; flyer vision returns 503 and the scan
  visualizer runs as a labeled demo.

Storage is separate: `supabase` when both Supabase variables are set, otherwise
`json-file`. A `json-file` store is seeded once with three clearly-labeled
`seed:true` sample events so the deck is not empty.

## API

- `GET /api/health` -> `{ ok, ai, mode, store, eventCount, simulated: false }`.
- `GET /api/events?area=&category=` -> `{ events, count, simulated: false }`,
  newest first, case-insensitive exact-match filters.
- `POST /api/events { title, date, time, venue, area, category, description?,
  imageUrl? }` -> `201 { event }`; bad input -> `400`.
  Title 3-120; date `YYYY-MM-DD`, real and within 1 year past / 3 years future;
  time 1-80; venue 1-120; area 1-60; category 1-40; description up to 2000;
  imageUrl up to 2000 and http(s), data:image or a CSS linear-gradient.
- `POST /api/events/:id/like` -> `{ id, likes, passes }`; unknown ID -> `404`.
- `POST /api/events/:id/pass` -> `{ id, likes, passes }`; unknown ID -> `404`.
- `POST /api/flyer` multipart `image` (jpeg/png/webp, up to 5MB) ->
  `{ ok, ai: true, provider: "gemini", model, extracted, simulated: false }`.
  Missing or oversize file -> `400`; no key -> `503`; provider failure -> `502`.

Rate limits: 120 requests per 15 minutes on `/api/`, 200 per 15 minutes on
likes and passes. Request bodies are capped at 32kb except the flyer upload.

## Verify

There is no automated suite yet. Boot the app with no env and check:

```bash
curl http://localhost:3015/api/health
# {"ok":true,"ai":false,"mode":"no-key","store":"json-file","eventCount":3,"simulated":false}
curl -X POST http://localhost:3015/api/events -H "content-type: application/json" -d "{\"title\":\"Test event\",\"date\":\"2026-12-20\",\"time\":\"18:00\",\"venue\":\"Town Hall\",\"area\":\"center\",\"category\":\"music\"}"
```

Adding `npm test` and CI is board work ER-002 and ER-003.

## License

ISC License - Rudra-Attri-Pandey.
