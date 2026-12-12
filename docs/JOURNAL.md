# Journal

Append-only. One entry per visit, newest at the bottom. Date, worker, what
changed, and anything the next worker needs to know.

## 2026-12-12 - room opened, agent entry points added

Worker: OpenCode agent

- Fast-forwarded `main` from `5ca93cd` to `c5879d2` (the live app link
  commits). No tracked local changes were present.
- Added `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `llms.txt` and this journal.
- Added `ROOM.md` with 11 board rows.
- Added `.github/pull_request_template.md`; the repo had no `.github` folder.
- Added `SKILL.md`; the repo had no skill guide.
- Added a short agent section in `README.md`.
- Verified: `GET /api/health` returns `mode: "no-key"`, `store: "json-file"`,
  `simulated: false`, and the app boots on port 3015 with no env.
- Note: there is no test directory, no `npm test` and no CI. ER-002 and ER-003
  are the foundation for every later test task.

Next worker: ER-001 is mechanical. ER-002 and ER-003 unblock the rest. ER-005
and ER-006 protect the behavior users actually hit. Do not commit `.env`,
`data/`, uploaded flyers or real attendee details.

## 2026-12-12 - parked pending deep research

Worker: OpenCode agent

- Owner parked application work while a deep research pass evaluates the
  location-aware discovery concept and a possible product-direction change.
- Board rows stay `open` but are not claimable until the owner reopens the
  room. ER-002 and ER-003 remain the foundation when work resumes.
- No code, route, validation rule, rate limit or capability claim changed.

