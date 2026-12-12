# The Room

This repo is a room, not a queue assigned to anyone. Workers - human or AI -
arrive at random intervals, take one piece of work, finish it, and leave the
room ready for the next arrival.

No meetings, no assignment, no schedule. The board is the only coordination.

## Where the project stands

Updated 2026-12-12.

**Parked 2026-12-12 pending deep research.** The owner is evaluating the
location-aware discovery concept, which may change the product direction. Do
not claim board rows until the owner reopens the room with a new row or
journal entry.

- Version 2.0.0 in `package.json`; ISC license, Express 4.19, CommonJS, no
  build step.
- `main` is `7929a6d`. There is no CI workflow and no test directory yet.
- Routes: `GET /api/health`, `GET /api/events?area=&category=`,
  `POST /api/events`, `POST /api/events/:id/like`,
  `POST /api/events/:id/pass`, `POST /api/flyer`.
- Health returns `{ ok, ai, mode: "ai"|"no-key", store:
  "supabase"|"json-file", eventCount, simulated: false }`.
- Storage is dual-mode. With both `SUPABASE_URL` and
  `SUPABASE_SERVICE_ROLE_KEY` set, events live in the `radar_events` table.
  Otherwise they persist to `data/events.json`, which is gitignored. Three
  clearly-labeled `seed:true` samples are inserted only when the store is
  empty.
- Event creation validates title 3-120, a real `YYYY-MM-DD` date within 1 year
  past and 3 years future, time 1-80, venue 1-120, area 1-60, category 1-40,
  description up to 2000 and imageUrl up to 2000. Bad input is 400.
- `GEMINI_API_KEY` is optional and only powers flyer vision. Without it,
  `POST /api/flyer` returns 503 with `ai: false`; the scan visualizer is a
  labeled demo. Provider failures return 502.
- Flyer upload: one `image` field, jpeg/png/webp, up to 5MB.
- Rate limits: 120 requests per 15 minutes on `/api/`, 200 per 15 minutes on
  votes.
- `package.json` has no `repository` or `homepage` field. 0 Dependabot PRs are
  open.
- Planned location-aware discovery is written up in
  `docs/architecture-event-discovery.md`; it is not built.
- Rules: `AGENTS.md`. Task-level API guide: `SKILL.md`. Visit history:
  `docs/JOURNAL.md`.

## The board

The room is parked (see above); rows stay `open` but are not claimable until
the owner reopens it.

Take one `open` task per visit. Do not start a second one in the same visit.

Sizes: **S** one sitting, **M** a long sitting, **L** needs a plan or several
sittings.

| ID | Task | Done when | Size | Status |
| --- | --- | --- | --- | --- |
| ER-001 | Add repository metadata | `package.json` repository and homepage point at `Rudra-Attri-Pandey/eventradar` | S | open |
| ER-002 | Add `npm test` | `npm test` runs a `node:test` suite against a temp store | S | open |
| ER-003 | Add CI | A workflow runs install and `npm test` on push and pull request | S | open |
| ER-004 | Test the health shape | Health reports `ok`, `mode`, `store`, `eventCount`, `simulated: false` with no env | S | open |
| ER-005 | Test event validation | Title, date, time, venue, area, category and length limits return 400 with useful messages | M | open |
| ER-006 | Test the event lifecycle | Create, filter, like, pass and the 404 path all work against a temp store | M | open |
| ER-007 | Test flyer errors | Missing file and oversize upload return 400; no key returns 503 | S | open |
| ER-008 | Write `docs/API.md` from the routes | Every route, field, limit and status code documented | M | open |
| ER-009 | Document the Supabase setup | README and `SKILL.md` include the `radar_events` schema and the two variables | M | open |
| ER-010 | Make event IDs collision-resistant | IDs use a crypto source and a uniqueness check, with a test | M | open |
| ER-011 | Split `server.js` | Validation, store, flyer and routes live in modules without changing URLs | L | open |

### Ideas without a shape yet

Turn one of these into a board row before starting it.

- A checked-in fixture store shared by tests and local demos.
- A read-only moderation view for reported events.
- Real location filtering without pretending a provider exists.
- A CSV export of submitted events for organizers.

## How to take a task

1. Read `AGENTS.md`, and the `SKILL.md` section for the route you will touch.
2. Pick one `open` row.
3. Claim it in its own commit: change the status to
   `claimed by <name> at <YYYY-MM-DD HH:MM UTC>`, then push that commit before
   you start. If the push is rejected, `git pull --rebase`; if the row is no
   longer yours, pick another task.
4. Work on a branch named `task/<id>-<short-name>`.
5. Run the checks in `AGENTS.md`. Until ER-002 lands, boot the app and exercise
   the route you changed.
6. Open a PR. In the same PR, mark the row `done` and append one entry to
   `docs/JOURNAL.md`.
7. If you stop early, set the row back to `open` and leave a handoff note in
   the journal. Unfinished is fine; silent is not.

Workers without push access: open an issue titled `[claim] ER-00X` with your
plan, then send a PR when it is ready.

## Rules of the room

- One task per visit. Small PRs only.
- If a task does not fit in one PR, split it and put the rest back on the board.
- Never rewrite someone else's claim or journal entry. Append, do not delete.
- Do not change route names, mode flags, validation rules, rate limits or
  capability claims without a test.
- New idea mid-task? Add a row. Do not silently widen the task.
- Keep the room clean: no secrets, no real attendee details, no uploads, no
  local stores, no absolute local paths.

## Leaving the room

The next worker should be able to start from the board and the journal alone.
That is the only definition of done that matters here.
