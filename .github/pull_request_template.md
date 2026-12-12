# Pull request

**Task:** ER-00X (from `ROOM.md`)

**What changed:**
-
-

**Checks:**
- [ ] App boots with no env and `GET /api/health` reports `mode: "no-key"`, `store: "json-file"`, `simulated: false`
- [ ] Event validation and status codes are unchanged
- [ ] No AI extraction, confidence score or provider response is fabricated
- [ ] Flyer without a key still returns 503, not fake data
- [ ] Rate limits and the 5MB upload cap are unchanged
- [ ] No `.env`, `data/`, uploads, logs or real attendee details added
- [ ] Board row updated in `ROOM.md`
- [ ] Journal entry added to `docs/JOURNAL.md`

**Notes for the next worker:**
