# Spec: Upgrade LiveKit to the newest versions

**Status:** Approved
**Date:** 2026-12-31
**Built from:** intent.md (Approved 2026-12-31)

> Stage 2 — DESIGN. What must be true after the upgrade.

## The idea in short

We change versions, not behaviour. The caller must not notice anything.
We upgrade **one thing at a time** and test after each one. If a test fails, we know which upgrade did it.

```text
tests on the OLD versions  →  Agents library  →  LiveKit server  →  lk tool  →  Claude skills  →  real call
     (starting point)            + tests            + tests         + commands      + check
```

## Sample conversation (must be the same as today)

> **Maya:** Greets the caller, says she is Maya from Bright Smile Dental, and asks how she can help.
> **Caller:** When are you open?
> **Maya:** Says Monday to Friday, eight in the morning to five, closed on weekends.
> **Caller:** Can you book me a cleaning?
> **Maya:** Kindly says she can't book yet.

## Must do

**Agents library**

- [ ] Run all tests on the old versions first, and save the result. That is our "before".
- [ ] Move `livekit-agents` and its Deepgram and OpenAI plugins from 1.8.13 to 1.9.7, in `uv.lock`.
- [ ] Move `livekit-api` from 1.2.3 to 2.1.0. Set the main `pyproject.toml` to `>=2.1.0` and correct the old comment.
- [ ] Rebuild the agent's Docker image, so the container uses the new versions too.

**LiveKit server**

- [ ] Change the image in `docker-compose.yml` from `v1.13.11` to `v1.14.1`. Keep it pinned (one exact version).
- [ ] The server still says `healthy`, and Maya still joins a new room.

**`lk` tool (on the Mac)**

- [ ] Update from 2.18.2 to 3.0.2 with Homebrew (the Mac app installer we used before).
- [ ] Try every `lk` command written in `README.md`, `CLAUDE.md` and the dental `README.md`. Each one still works.

**Claude skills**

- [ ] Look inside the two old skills on the Mac (`livekit-agents`, `livekit-simulations`), then remove them.
- [ ] Install the 10 new skills **in this project only**, for Claude Code.
- [ ] `CLAUDE.md` and `/new-spec` name the new skills.

**Make the repo true again**

- [ ] `README.md`: dental project "In progress", agents folder no longer "coming next", new server version.

**Final proof**

- [ ] The full test run passes on the new versions, with the Docker stack running so nothing is skipped by accident.
- [ ] You make one real call to Maya on the local server and are happy with it.

## Nice to have

- [ ] Compare the voice speed and first-word time before and after.
- [ ] Try `lk agent debugger` once. It lets Claude type to Maya and read her answers.

## Not in this version (out of scope)

- Agents 2.0. It is still a beta (a test version).
- Simulations, evals, GitHub tests, decision guardrails, the Cloud MCP. See `progress/course-tracker.md`.
- Any change to Maya's code, voice, brain or instructions.

## Parts we will use

| Part                     | From     | To      | Where it lives                       |
| ------------------------ | -------- | ------- | ------------------------------------ |
| LiveKit Agents + plugins | 1.8.13   | 1.9.7   | `uv.lock`                          |
| `livekit-api`          | 1.2.3    | 2.1.0   | `uv.lock`, main `pyproject.toml` |
| LiveKit server           | v1.13.11 | v1.14.1 | `docker-compose.yml`               |
| `lk` tool              | 2.18.2   | 3.0.2   | Your Mac                             |
| Claude skills            | 2 old    | 10 new  | `.claude/skills/` in this repo     |

Ears, brain and voice stay the same: Deepgram Nova-3, `gpt-6-luna`, Deepgram Aura-2.

## What the docs say

- [Agents releases](https://github.com/livekit/agents/releases): 1.9.1 and later need `livekit-api` 2. The breaking changes from
  1.9.0 to 1.9.7 are about parts we don't use (outgoing calls, avatars, other voice companies).
- [Server v1.14.0 release](https://github.com/livekit/livekit/releases/tag/v1.14.0): fixes security problems, and says everyone on
  v1.13.11 or older should upgrade. Two changes can break old clients; the notes say current LiveKit SDKs don't use the first one,
  and the second is about storing data blobs, which we don't do.
- [Move to `lk` 3](https://docs.livekit.io/reference/developer-tools/livekit-cli/migrate-to-v3.md): `lk` now signs in with your account.
  A command with `--api-key` and `--api-secret` still uses the key, so our local commands should keep working.
- [Agent Skills](https://docs.livekit.io/reference/developer-tools/agent-skills.md): "If you installed the earlier `livekit-agents` or
  `livekit-simulations` skills, delete them and install the current skills."
- [`lk skills`](https://docs.livekit.io/reference/developer-tools/livekit-cli/skills.md): installs into the current project by default.
  `--skip-mcp` leaves our `.mcp.json` alone. We commit `skills-lock.json` together with the skills.

**Already checked (2026-12-31)**

- A trial run of `uv lock` found versions that fit together.
- Every LiveKit name our code and tests import still exists in 1.9.7 and 2.1.0. This shows the code loads, not that it behaves the same.
- The server image `v1.14.1` exists for Apple chips (arm64).
- The new skills have an MIT license, so we may publish them in our public repo.

## Concerns

1. **`lk` 3 will ask you to sign in.** Cloud commands have no key in them. The first one asks: sign in, or keep using API keys?
   I suggest signing in, because evals and transcripts need it later. You do this step yourself, in the browser. It lasts 30 days.
2. **Going back.** The library and server are easy to undo: put the old `uv.lock` and `docker-compose.yml` back. The `lk` tool is harder,
   because Homebrew normally offers only the newest version. So we do `lk` after the library and server are proven.
3. **The voice speed test can fail by bad luck.** It depends on the network. If it fails, we run it again before blaming the upgrade.
4. **We don't touch `agents/dental_receptionist/`.** Its version rule `~=1.8` already allows 1.9.7, so no change is needed. The spec gate
   also blocks that folder, because every dental plan is closed.
5. **One comment may become old.** `agent.py` says our plugin doesn't know how to switch off thinking for `gpt-6-luna`. Version 1.9.2 added
   that model, so this may no longer be true. Our setting still works either way. We check it in the next dental spec.
6. **Removing the old skills affects your other projects.** You approved this. Your older `dental-receptionist` project has its own copy,
   so that one stays.
