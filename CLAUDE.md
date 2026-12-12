# CLAUDE.md

EventRadar is an Express app (ISC) for local community event discovery. Users
submit events, browse a shared deck and like or pass on them. Events persist to
Supabase PostgREST when both Supabase variables are set, or to a gitignored
JSON file otherwise. Gemini vision can read a flyer when `GEMINI_API_KEY` is
set; without a key the flyer endpoint returns an honest 503. There is no auth.

Repo rules, layout and commands live in `AGENTS.md` and are imported below.
Task-level usage lives in `SKILL.md`.

@AGENTS.md

@SKILL.md

## Quick check before you finish

```bash
npm ci
npm start
# then GET http://localhost:3015/api/health
```
