# Week 9 Submission (The Software Factory: Generate & Critique) — Mustafa Par

**Repository:** https://github.com/MustafaPar/week9-event-rsvp

The Event RSVP app was generated with bolt.new from `starter/PROMPT.md` and exported to
`event-rsvp/`. I signed in to Bolt; Claude Code operated it, then evaluated the app against its real database, using the same public client a
visitor's browser uses, and in a real browser.

| Deliverable | Link |
|---|---|
| Exported app | [`event-rsvp/`](https://github.com/MustafaPar/week9-event-rsvp/tree/main/event-rsvp) |
| README (prereqs, install, run, env) | [`event-rsvp/README.md`](https://github.com/MustafaPar/week9-event-rsvp/blob/main/event-rsvp/README.md) |
| Writeup | [`writeup.md`](https://github.com/MustafaPar/week9-event-rsvp/blob/main/writeup.md) |
| Evidence: probe output per version, Bolt's replies, screenshot | [`evidence/`](https://github.com/MustafaPar/week9-event-rsvp/tree/main/evidence) |

- **Iterations:** 3 prompts to Bolt: the spec unchanged, then two re-prompts built on test evidence.
  These produced 3 versions of one app, followed by fixes made outside Bolt.
- **Fixed by re-prompting Bolt:**
  - Concurrent "yes" RSVPs overbooked an event in 5 of 10 runs; after the fix, 0 of 10.
  - Capacity could be lowered below the number of attendees. Bolt's first fix broke every capacity
    decrease, and a second re-prompt fixed that regression.
  - Attendee emails were public, and any visitor could overwrite another person's RSVP.
- **Fixed outside Bolt, by Claude Code:**
  - Links did not match the hash router, so the create, detail and edit pages could not be reached
    from the UI (present in all Bolt versions).
  - Every event page was blank after Bolt's privacy change (a regression introduced in v2).
  - Past event dates were accepted (fixed in the UI only; the writeup states this limit).
  - `npm run lint` failed with 2 errors.
- **Final state:** lint, typecheck and build pass. The probes and a browser walkthrough confirm each
  fix.
