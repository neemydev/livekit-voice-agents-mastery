# Intent: Upgrade LiveKit to the newest versions

**Status:** Approved  <!-- Draft → Approved --> (approved by user 2026-12-31)
**Author:** neemydev
**Date:** 2026-12-31
**Course lesson:** none. Comes from the LiveKit December 2026 emails.

> Stage 1 — PLAN. Written in the user's own words. No technical design here.

## Problem
My LiveKit tools are a few versions behind the docs. If I start chapter 5 (tools) now,
the docs and my code may not match. The LiveKit server also has a security update I don't have.

| Thing | Now | Newest (checked 2026-12-31) |
|---|---|---|
| LiveKit Agents (Python library) | 1.8.13 | 1.9.7 |
| LiveKit server (Docker) | 1.13.11 | 1.14.1 |
| `lk` command line tool | 2.18.2 | 3.0.2 |
| LiveKit skills for Claude | old set (2 skills) | new set (10 skills) |

## What I want (the outcome)
- Everything in the table is on the newest version.
- Maya works the same as before. A caller hears no difference.
- All tests pass on the new versions, and I have a real call with Maya on the local server.
- Every `lk` command in `README.md` and `CLAUDE.md` still works with `lk` 3.
- The repo tells the truth again:
  - `README.md` shows the dental project as in progress, not "Next", and shows the new server version.
  - The old comment about `livekit-api` in the main `pyproject.toml` is corrected.
  - `CLAUDE.md` and `/new-spec` name the new skills.

## Who uses it
Me, while learning. All four projects use the same server, so they all get the update.

## What I want to learn
- How to upgrade safely: read the release notes, change the versions, run the tests, make a real call.
- What a **lock file** does (`uv.lock` = the exact version of every package).
- What a "breaking change" is, and how to spot one that affects me.
- How to go back to the old versions if something breaks.

## Limits (constraints)
- Upgrade only. No new features for Maya here.
- Stay on Agents 1.x. Version 2.0 is still a beta (a test version); it gets its own spec later.
- Simulations, evals, GitHub tests and the Cloud MCP are **not** part of this. They are in `progress/course-tracker.md`.
- Free, except the tiny OpenAI and Deepgram cost of running the tests.

## Open questions
None left. Answered by the user on 2026-12-31:
- Updating `lk` and removing the two old skills on my Mac is OK, even though my other projects use them too.
- The new skills go **only in this project**, not as the LiveKit plugin.
