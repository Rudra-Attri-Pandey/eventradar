# GEMINI.md

EventRadar is an Express app (ISC) for local community event discovery. Users
submit events, browse a shared deck and like or pass on them. Events persist to
Supabase PostgREST when both Supabase variables are set, or to a gitignored
JSON file otherwise. Gemini vision can read a flyer when `GEMINI_API_KEY` is
set; without a key the flyer endpoint returns an honest 503. There is no auth.

Project instructions, layout and commands:

@./AGENTS.md

When you need to use the app rather than change it, load the API quick
reference:

@./SKILL.md

Verify any change by booting the app and exercising the route you touched. The
repo has no test script yet (board task ER-002).
