# Progress Log

Newest entry at the top. Each entry: what we did, what we learned, what is next.

---

## 2026-12-31 — LiveKit upgrade, and a recap instead of a glossary (infra 002)

**Done**
- Read the LiveKit December emails and compared the docs with this repo. New topics are in `progress/course-tracker.md`.
- Spec `infra/002`, now **Tested**: Agents 1.9.7, server v1.14.1, `lk` 3.0.2, 10 new LiveKit skills.
- Tests before and after each step. Final run: 50 of 51 at first. The voice speed test missed by 0.03 s, then passed 2 of 2 repeat runs.
- New `RECAP.md`: one section per lesson. It replaces `GLOSSARY.md`, which is deleted.

**Learned**
- Upgrade one thing at a time. Then you know which one broke something.
- Run the same check on the old and new versions before you blame the upgrade.
- An unclear judge test fails at random. "No team name" made the judge reject "Bright Smile Dental".
- LiveKit waits to speak until someone in the room is listening.
- `lk` 3 signs in with your account by default. Local commands with `--api-key` don't need it.

**Next**
- Small dental plan: fix the wording of `test_steers_off_topic_back`.
- `/lesson voice-ai-foundations` chapter 5: tools.

---

## 2026-11-27 — Maya: better instructions and clinic facts (dental receptionist 003 + 004)

**Done**
- Spec 003 (2026-11-26, **Tested**): the brain is now `gpt-6-luna` with thinking off. First word 0.67 s, was 0.86 s.
- Lesson: Voice AI Foundations chapter 4, Writing great agent instructions.
- Spec 004 (intent, spec, plan), now **Tested**. The receptionist is **Maya**.
- New instructions in 5 parts: who she is, how to speak, goals, clinic facts, safety rules.
- Maya speaks first from `on_enter()`, not from the startup code.
- The ears also know "Dr. Chen" and "Dr. Park".
- 10 behaviour tests, written first: 6 red on the old agent, then all green. Full run: 51 passed.
- Real call on the local server: "Maya works fine".
- Glossary: guardrails, output rules, persona, voice prompting, on_enter.

**Learned**
- A voice prompt is not a text prompt. The LLM doesn't know it will be spoken, so we tell it.
- Order matters: who she is at the top, safety rules at the bottom. The start and end get the most attention.
- Write personality as things she does ("use the caller's name"), not only words like "warm".
- Fixed facts go in the prompt. Changing data (free times) will come from tools.
- An old test can change on purpose: "must not give hours" became "gives the right hours".
- `session.start(..., capture_run=True)` lets a test check the `on_enter` greeting.
- Tests that pass before the change are still useful: they guard what must not break.
- The voice speed test failed once (1.22 s), then passed twice. Network slow-downs happen; run it again before you worry.
- Our plugin doesn't know `gpt-6-luna`, so "thinking off" must be set by hand.

**Next**
- `/lesson voice-ai-foundations` chapter 5: tools. Maya learns to look things up, and later to book.

---

## 2026-11-25 — Watching a call: dental receptionist 002 (session events)

**Done**
- Lesson: Voice AI Foundations chapter 3, Understanding AgentSession.
- Wrote intent, spec and plan for `specs/dental_receptionist/002-session-events/`. The plan is now **Tested**.
- New `call_logger.py`: one `[call]` line per event (states, what was said, reply timing, why the call ended).
- The ears now know the clinic name: `keyterm=["Bright Smile Dental"]`.
- One command shows only the `[call]` lines from Docker's JSON logs (with `jq`).
- Tests: 11 new, red first, then green. Full run: 44 passed.
- Real call on the local server: every kind of line showed up.
- Rules: one branch per feature (now paused, we work on `main`). One commit per spec, only when Tested.
- Glossary: chapter 3 terms (VAD, turn detection, events, states, ...), plus branch and pull request.

**Learned**
- A session lives in 4 stages: created → started → running → closed. Cleanup is automatic.
- In LiveKit 1.8 every session gets a Silero VAD for free. The course still says to add it by hand.
- VAD only hears "voice or not". The turn detector decides if you're really done.
- Keep event handlers thin. Put the logic in plain functions, so tests can check them without a call.
- Agent states fire even in a text-only test; user states need a microphone.
- A noisy room makes VAD say "speaking" while STT finds no words. Fix later: noise cancellation (ch. 7).
- The logger found a real problem: the brain takes 2.0-2.5 s for its first word. Budget: 0.5 s.

**Next**
- Spec 003: faster replies. Start with a failing speed test for the LLM's first word.
- Then `/lesson voice-ai-foundations` chapter 4: writing great agent instructions.

---

## 2026-11-23 — First voice agent: dental receptionist 001

**Done**
- Lessons: Voice AI Foundations chapters 1 (what is voice AI) and 2 (project setup).
- Wrote intent, spec and plan for `specs/dental_receptionist/001-first-agent/`. The plan is now **Tested**.
- Built the agent: Deepgram ears and mouth, OpenAI brain (`gpt-5.4-mini`), local turn detector.
- It greets callers as Bright Smile Dental. It doesn't make up hours or bookings.
- Runs in Docker next to my own LiveKit server. One extra compose file switches it to LiveKit Cloud.
- Talked to it 3 ways: console (terminal), local server (Meet page), LiveKit Cloud.
- Tests: 5 new (3 behavior, 1 voice speed, 1 joins a room). Full run: 33 passed.
- Added about 40 glossary terms, and a new Docker group.

**Learned**
- Each call is a "job" that runs in its own process. `async`/`await` lets one call listen while it waits for the LLM.
- Choppy voice was the network, not the code: Deepgram's USA server was too slow from here. The EU server fixed it.
- A speed test proves the fix. Using the median of 3 tries stops one unlucky try from failing it.
- Each container has its own `127.0.0.1`. The agent shares livekit's network, so the audio address works.
- Multi-stage build + `.dockerignore`: a smaller image, with no `.env` inside.
- An LLM judge test fails when the intent is unclear. Make the intent clearer; don't make the check weaker.
- Use headphones in console mode, or the agent hears itself and answers itself.

**Next**
- `/lesson voice-ai-foundations` chapter 3: Understanding AgentSession.
- Then spec 002: give the receptionist real clinic facts (hours, prices).
- Later: Postgres + pgvector in the same compose file, when the agent needs a database.

---

## 2026-11-20 — Self-hosted LiveKit server running in Docker

**Done**
- Wrote and approved intent, spec and plan for `specs/infra/001-local-livekit-server/`. The plan is now **Tested**.
- `docker compose up -d` starts LiveKit `v1.13.11` locally. Settings in `infra/livekit/livekit.yaml`, every line commented.
- Ports: 7880 signaling/API, 7882 UDP media (main), 7881 TCP media (backup). Mapped to `127.0.0.1` only.
- 3 new tests (server says OK, create/list/delete a room, wrong secret refused). With the server off they skip.
- Real media test: the demo bot streamed video, and I saw it in my browser through my own server.
- Added 24 glossary terms (SFU, P2P, MCU, signaling, ICE, UDP mux, bind address, health check, ...).

**Learned**
- An SFU gets each track **once** and forwards copies. No mixing, so it's fast. P2P and MCU don't scale as well.
- Signaling (setup talk, WebSocket 7880) and media (the sound itself, UDP 7882) take different roads.
- In a container, the server must listen on `0.0.0.0`, and it must tell browsers to send media to `127.0.0.1`.
- The server log shows which road won: `[selected] udp4 127.0.0.1:7882`. That is ICE at work.
- A container can say "healthy" while media still fails. Only a real media test proves it.

**Next**
- Start a new chat, so the `livekit-docs` MCP server loads.
- Spec 002: our first voice agent, connected to the local server. Decide: agent on the Mac first, or in Docker?

---

## 2026-11-19 — Four projects, Docker, GitHub-ready

**Done**
- Decided the four projects: `dental_receptionist`, `restaurant` (multi-agent), `healthcare`, `contact_center`.
- Code goes in `agents/<project>/`, specs in `specs/<project>/NNN-<feature>/`. Inner layout: decided per project later.
- Spec gate now works per project: code is allowed only while that project has an open plan (Approved or Built).
- Added `.env.example` (key names only) so the repo is safe to publish on GitHub.
- All projects will run in Docker (Docker 29 + Compose installed). Docker files come with the first project's plan.

**Learned**
- Python can't import folder names with dashes, so project folders use underscores.
- Wrote the tests for the new gate rule first, watched 7 fail, then changed the hook until all 25 passed.

**Next**
- Add LiveKit Cloud keys to `.env`. First commit.
- `/lesson voice-ai-foundations`, then `/new-spec dental_receptionist ...`.

---

## 2026-11-19 — Adopted Anthropic's AI-native SDLC playbook

**Done**
- Specs are now one folder per agent with 3 files: `intent.md` → `spec.md` → `plan.md`.
- New shortcut `/plan` (plan mode, then build). `/new-spec` now does intent + spec.
- Two hooks: `protect_env` (keeps `.env` away from Claude) and `spec_gate` (no agent code before the plan is Approved).
- First feedback loop: `uv run pytest` runs 24 tests for the hooks. All pass.
- Turned on git.

**Learned**
- A **skill** is advice Claude should follow. A **hook** is a rule the tool enforces every time.
- The tests caught a real mistake: `.env.example.bak` was blocked by accident. Fixed it.
- Each stage writes a small file, so the next stage (or a new chat) can pick up where we left off.

**Next**
- Add LiveKit Cloud keys to `.env`.
- `/lesson voice-ai-foundations`, then `/new-spec` for the first agent.

---

## 2026-11-19 — Project setup

**Done**
- Tested the OpenAI, Deepgram and Speechmatics API keys. All three answered with real results.
- Added the LiveKit docs MCP server (`.mcp.json`), so Claude reads the latest docs.
- Created `CLAUDE.md`, `specs/`, `progress/` and `.claude/commands/`.

**Learned**
- A key can be "valid" but still fail if the account has no credit. A real small request checks both.

**Next**
- Create a LiveKit Cloud project and add `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET` to `.env`.
- Start course: Track 1, "Voice AI Foundations".
- Write spec `001` for our first voice agent.
