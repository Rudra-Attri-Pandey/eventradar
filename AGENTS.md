# AGENTS.md

Guidance for AI coding agents working on EventRadar.

## What this is

EventRadar is a single-process Express application (ISC) for local community
event discovery. Users submit events, browse a shared deck, and like or pass on
them. Events persist to Supabase PostgREST when both Supabase variables are set,
or to a gitignored JSON file otherwise. Gemini vision can read a flyer when
`GEMINI_API_KEY` is set; without a key the flyer endpoint returns an honest 503
and the scan animation stays a labeled demo. There is no auth; the demo is
rate-limited only.

## Start here

Contributing at random? `ROOM.md` holds the live board, the claim protocol and
the current state. This file holds the rules you must follow while you work.
Task-level usage lives in `SKILL.md`.

## Hard constraints

- Express 4.19, CommonJS (`require`) only, no build step, no new frameworks.
- No environment variable is required at startup. Supabase is used only when
  both `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` are set; otherwise the
  store is `data/events.json`, which is gitignored.
- The three `seed:true` sample events are clearly labeled and inserted only
  when the store is empty. Keep the `seed` flag and the sample tag.
- AI is optional and scoped to flyer vision. Never fabricate an extraction,
  a confidence score or a provider response. Without `GEMINI_API_KEY` the
  flyer endpoint returns 503 with `ai: false`.
- Preserve the status contract: `201` on event creation, `400` on validation,
  `404` for an unknown event on like/pass, `502` when the provider fails, and
  `503` when flyer vision is unavailable.
- Validation: title 3-120, `YYYY-MM-DD` real date within 1 year past and 3
  years future, time 1-80, venue 1-120, area 1-60, category 1-40, description
  up to 2000, imageUrl up to 2000 and http(s)/data:image/linear-gradient only.
- Rate limits are 120 requests per 15 minutes on `/api/` and 200 per 15
  minutes on votes. Do not remove them without a board row.
- Flyer uploads accept one `image` field, jpeg/png/webp, up to 5MB. Keep the
  multer error mapping to 400.
- Event IDs are `ev_<base36 time>_<random>`. Uniqueness is not enforced beyond
  that; making them collision-resistant is board task ER-010.
- `server.js` owns the routes and store. Do not rename or reshape them without
  updating `README.md`, `SKILL.md` and tests.
- Never commit `.env`, `.env.local`, `data/`, `*.db`, logs, uploaded flyers or
  real attendee details. Use synthetic fixtures.
- Keep the static and API surface as one Express process.

## Layout

- `server.js` - Express app, validation, store, rates and flyer vision
- `supabase.js` - thin PostgREST helpers
- `app.js`, `index.html`, `styles.css` - the single-page deck UI
- `docs/architecture-event-discovery.md` - planned location-aware discovery
- `SKILL.md` - task-level API guide; `CLAUDE.md`, `GEMINI.md` and `llms.txt`
  are thin entry points - change this file or `SKILL.md`, not them

## Commands

```bash
npm install
npm start
# http://localhost:3015, or the first free port in 3015-3099
```

There is no test directory and no `npm test` script yet (board task ER-002).
There is no CI workflow yet (board task ER-003). Until then, verify by booting
the app and exercising the routes with curl or the UI.

## Style rules

- CommonJS, two-space indent, single quotes; match the file you edit.
- Validate request bodies at the route boundary and return JSON errors.
- Do not log secrets, API keys, uploads or full request bodies.
- New routes need a test once the suite exists.
- Keep changes focused. Put follow-up ideas on the board instead of widening
  the task.

## Before committing

- The app starts with no env and `GET /api/health` reports
  `mode: "no-key"`, `store: "json-file"`, `simulated: false`
- Creating an event returns 201; a bad date or missing field returns 400
- Like/pass on an unknown ID returns 404
- No `.env`, `data/`, uploads, logs or `node_modules` are staged
- The board row is updated in `ROOM.md` and an entry is appended to
  `docs/JOURNAL.md`
