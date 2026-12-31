# Recap

Open this first. It tells you where you are, then what you learned, one lesson at a time.
Each new word is explained inside the lesson where you met it.

## 👉 Start here

- **Where I am:** Voice AI Foundations, chapters 1-4 of 13 done.
- **What works today:** Maya, a dental receptionist you can call. She greets you, answers questions about the clinic,
  and refuses unsafe requests. She can't book yet.
- **Just finished:** LiveKit upgrade, so our code matches the newest docs ([spec](specs/infra/002-upgrade-livekit/spec.md)).
- **Next lesson:** chapter 5, Maya's first tool (checking free times).

**Try Maya in 1 minute** (wear headphones): `uv run python -m dental_receptionist.agent console`

## The story so far

| # | Lesson | In one line |
|---|---|---|
| 1 | [LiveKit Architecture](#1-livekit-architecture) | A server in the middle passes everyone's sound along |
| 2 | [Ch. 1: What is voice AI?](#2-chapter-1-what-is-voice-ai) | Ears → brain → mouth, and it must be fast |
| 3 | [Ch. 2: The first agent](#3-chapter-2-project-setup-and-the-first-agent) | An agent is a program that waits for calls |
| 4 | [Ch. 3: AgentSession](#4-chapter-3-understanding-agentsession) | One session = one call, and it tells you what is happening |
| 5 | [Ch. 4: Instructions](#5-chapter-4-writing-great-instructions) | Write for the ear, not for the eye |
| 6 | [The LiveKit upgrade](#6-the-livekit-upgrade) | Change one thing at a time, and test after each one |
| + | [How we work](#how-we-work) | Plan first, prove it, then commit |

---

## 1. LiveKit Architecture

**Summary:** A call happens in a **room**. Everyone in it sends their sound once to the LiveKit server. The server passes a copy to the others.

**What we built:** our own LiveKit server in Docker ([spec](specs/infra/001-local-livekit-server/)). A demo bot sent video through it, and it showed in the browser.

**The words**
- **Room:** the place where a call happens.
- **Participant:** anyone in the room. A person, a phone caller, or an AI agent.
- **Track:** one stream of sound or video, like your microphone.
- **SFU:** the kind of server LiveKit is. It forwards copies and doesn't mix them, so it stays fast.
- **Signaling and media:** two separate roads. Signaling is the setup talk ("who are you, which room?", port 7880). Media is the sound itself (port 7882).
- **UDP and TCP:** two ways to send data. UDP never waits for lost pieces, so live voice prefers it. TCP waits, so it is our backup.
- **Access token:** a signed ticket that lets one participant into one room.
- **Container:** an app packed with everything it needs. Docker runs it. An **image** is the recipe, a **container** is the cooked meal.
- **Docker Compose:** starts several containers with one command: `docker compose up -d`.
- **Port:** a numbered door on a computer. **Port mapping** connects a door on your Mac to a door in the container.
- **Health check:** a small question Docker asks every few seconds: "are you ready?"
- **ICE:** how both sides find a road that works for the sound. They try several addresses and keep one.
- **P2P and MCU:** two other ways to run calls. P2P has no server, so it gets slow with more people. An MCU mixes everything, which is heavy work.

**Remember**
- "Healthy" only means the server answers. Only a real call proves that sound works.
- The keys `devkey` / `secret` are public. Use them only on your own computer.

---

## 2. Chapter 1: What is voice AI?

**Summary:** A voice agent does three jobs on every turn: listen, think, speak. People notice delay, so each job must be quick.

```text
you speak → STT (ears) → LLM (brain) → TTS (mouth) → you hear the reply
```

**The words**
- **STT (Speech-to-Text):** turns speech into text.
- **LLM (Large Language Model):** reads the text and writes a reply.
- **TTS (Text-to-Speech):** turns the reply into a voice.
- **Voice pipeline:** the three steps together.
- **Realtime model:** one model that hears and speaks directly, with no text step in the middle.
- **WebRTC:** the technology that carries live sound with very little delay. LiveKit is built on it.
- **Latency budget:** the time you may use between "caller stops" and "agent starts". The goal is about half a second.

**Remember**
- Every step uses part of the budget. One slow step makes the whole agent feel slow.

---

## 3. Chapter 2: Project setup and the first agent

**Summary:** The agent is a program that stays on and waits. When a call starts, LiveKit sends it into the room.

**What we built:** the first dental receptionist ([spec](specs/dental_receptionist/001-first-agent/)). It runs in Docker, and we talked to it in 3 ways: terminal, local server, LiveKit Cloud.

**The words**
- **AgentServer:** the program that waits for calls.
- **Job:** one call given to the agent.
- **Dispatch:** sending an agent into a room by name (`dental-receptionist`).
- **Agent:** who it is. Its instructions, and later its tools.
- **AgentSession:** the live call. You plug in the ears, brain and mouth here.
- **Plugin:** a small package that connects LiveKit to one company, like Deepgram, with your own key.
- **LiveKit Inference:** the other way. LiveKit Cloud runs the models, with no key per company.
- **async / await:** lets the agent keep listening while it waits for the brain.
- **Echo:** without headphones, the agent hears itself and answers itself.
- **Class:** a template in Python. `class Receptionist(Agent)` means "a Receptionist is a kind of Agent".
- **Decorator:** the `@...` line above a function. `@server.rtc_session` means "run this when a call starts".
- **Run modes:** `console` (terminal, no server), `dev` (restarts when you save), `start` (real use).
- **Build cache:** Docker reuses the steps that didn't change. So we install packages first and copy our code last.
- **Multi-stage build:** build with all the tools, then keep only the result. The image is smaller and safer.
- **Override file:** a second Compose file that changes a few settings. Ours switches from the local server to LiveKit Cloud.

**Remember**
- We measure speed 3 times and use the **median** (the middle one), so one unlucky try doesn't count.
- Choppy voice was the network, not our code. The EU Deepgram server fixed it, and a speed test proved it.
- Each container has its own `127.0.0.1` ("this machine"). Our agent shares the server's network, so they can find each other.

---

## 4. Chapter 3: Understanding AgentSession

**Summary:** One session is one call. While it runs, it sends out messages about what is happening, and we can write them down.

**What we built:** a call logger ([spec](specs/dental_receptionist/002-session-events/)). It prints one `[call]` line per event, like this:

```text
[call] CALLER said: "Is this Bright Smile Dental?"
[call] AGENT said: "Yes, this is Bright Smile Dental. How can I help?"
[call] timing: replied 0.84 s after you stopped
```

**The words**
- **The 4 stages of a session:** created → started → running → closed.
- **Event:** a message that says something happened. Your function runs each time.
- **Agent state:** what the agent is doing now: `listening`, `thinking` or `speaking`.
- **VAD (Voice Activity Detection):** answers only "is someone speaking right now?"
- **Turn detection:** answers a harder question: "are they finished, or just pausing?" Our small model decides from the sound of the voice.
- **Endpointing:** how long to wait before replying. Too short cuts people off. Too long feels slow.
- **Interruption:** the caller speaks over the agent, and the agent stops.
- **Keyterms:** special words you give the ears in advance, so "Bright Smile" isn't heard as "bright mile".

**Remember**
- Keep event functions quick. They run in the middle of the call.
- The logger found a real problem: the brain needed 2.0-2.5 s for its first word.
- **What we did about it (spec 003):** we switched the brain to `gpt-6-luna` with hidden thinking off. First word: **0.86 s before, 0.67 s after**, measured side by side.

---

## 5. Chapter 4: Writing great instructions

**Summary:** The brain doesn't know its words will be spoken. You must tell it, or it writes lists and symbols that sound strange.

**What we built:** Maya ([spec](specs/dental_receptionist/004-instructions-and-facts/)). She has a character, clinic facts and safety rules, and 10 tests check her.

**The words**
- **Instructions (system prompt):** the rules the brain reads before every reply.
- **Persona:** the character. Write what she *does*: "if the caller tells you their name, use it".
- **Output rules:** how to talk. Short sentences, no lists, "eight in the morning" and not "8 AM".
- **Guardrails:** what she must never do, like giving medical advice.
- **on_enter:** runs when Maya becomes the active agent. That is how she speaks first.

**Remember**
- Order matters. Who she is goes first, safety rules go last. The start and the end get the most attention.
- Facts that never change go in the instructions. Facts that change, like free times, come from tools (chapter 5).
- When the spec changes, a test may change on purpose. "Must not give hours" became "gives the right hours".

---

## 6. The LiveKit upgrade

**Summary:** LiveKit changes fast. We moved to the newest versions before chapter 5, one at a time, with all the tests after each step.

**What we did:** Agents 1.8.13 → 1.9.7, server 1.13.11 → 1.14.1, `lk` 2.18.2 → 3.0.2, and 10 new LiveKit skills for Claude ([plan with results](specs/infra/002-upgrade-livekit/plan.md)). Maya works the same as before.

**The words**
- **Breaking change:** a new version where something old stops working. Read the release notes to see if it touches you.
- **Lock file (`uv.lock`):** the exact version of every package. To go back, you put the old file back.
- **Pinned version:** you name one exact version (`v1.14.1`), so it can't change by itself.
- **Baseline:** the test results *before* a change. Without it, you can't tell what the change broke.
- **LLM judge:** an AI that decides if an answer is right. Its instructions must be very clear.

**Remember**
- A failed test isn't always a bug in the code. Our football test failed because its wording was unclear. The judge took "Bright Smile Dental" for a team name.
- To blame the upgrade, or clear it, run the same check on the old and the new version.
- Maya speaks only when someone in the room is listening.
- Local work needs no LiveKit Cloud sign-in. You need it for Cloud mode, simulations and evals.

---

## How we work

**Summary:** We agree on what to build before we build it. Each step writes one file, and you say yes to each one.

```text
intent (what and why) → spec (how it must behave) → plan (which files, which tests) → build → test → commit
```

- **Gate:** a stop until you say yes. Only you can approve a plan.
- **Hook:** a small script that enforces a rule every time. One protects your secret keys. One blocks code without an approved plan.
- **Red, then green:** write the test first, watch it fail, then write the code that makes it pass.
- **Flaky test:** passes and fails with no code change. Run it again, then fix the cause. Never delete it.
- **uv:** installs the packages and runs the code. `uv.lock` holds the exact version of each package.
- **uv workspace:** one repo with several Python packages that share one `uv.lock`. Each agent is one package.
- **Fixture:** a setup step that pytest (our test tool) runs around a test.
- **You commit, not Claude.** One commit per spec, when it is fully tested. Claude does it only when you ask.

**Git words**
- **Commit:** a saved snapshot of your files, with a message. You can always go back to it.
- **Push:** send your commits to GitHub. Before that, they are only on your Mac.
- **Branch:** a separate line of work. `main` is the finished one.
- **Pull Request:** a GitHub page that shows your changes and asks to add them to `main`.
- **Remote:** the address of your repo on GitHub. Ours uses your personal account, not the work one.
- **SSH key:** a pair of files that proves to GitHub who you are, with no password.

**Claude Code words**
- **`CLAUDE.md`:** the rules Claude reads at the start of every chat.
- **Skill:** saved instructions for one kind of task. It is advice. A hook is a rule.
- **MCP server:** gives Claude extra tools. Ours lets it read the LiveKit docs.

For the day-by-day diary, see [progress/log.md](progress/log.md). For all the courses, see [progress/course-tracker.md](progress/course-tracker.md).
