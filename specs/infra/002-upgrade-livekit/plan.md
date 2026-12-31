# Plan: Upgrade LiveKit to the newest versions

**Status:** Tested
**Date:** 2026-12-31
**Project:** infra
**Built from:** spec.md (Approved 2026-12-31)

> Stage 3 — BUILD PLAN. Made in plan mode, approved by the user in the chat on 2026-12-31.

## Context

Our LiveKit tools are a few versions behind the docs, and the server is missing a security update.
We want the newest versions before chapter 5 (tools), so the docs and our code match.
We change versions only. Maya must behave exactly as before.

## Files that change

| File                                                              | New or changed           | What changes                                                         |
| ----------------------------------------------------------------- | ------------------------ | -------------------------------------------------------------------- |
| `pyproject.toml` (main)                                         | changed                  | `livekit-api>=2.1.0`, and the old "Below 2.0" comment is corrected |
| `uv.lock`                                                       | changed                  | 6 LiveKit packages move up. Nothing else should move                 |
| `docker-compose.yml`                                            | changed                  | Server image `v1.13.11` → `v1.14.1`                             |
| `.claude/skills/`, `skills-lock.json`                         | new                      | The 10 new LiveKit skills, only in this project                      |
| `CLAUDE.md`                                                     | changed                  | Names the new skills; says how `lk` 3 signs in                     |
| `.claude/commands/new-spec.md`                                  | changed                  | Names the new skills                                                 |
| `README.md`                                                     | changed                  | Dental "In progress", agents folder text, server version badge       |
| `agents/dental_receptionist/README.md`                          | only if a command breaks | This folder is locked. If needed, we stop and I ask you first        |
| `RECAP.md`, `progress/course-tracker.md`, `progress/log.md` | changed                  | Updated at the end                                                   |

**On your Mac, outside the repo:** `lk` 2.18.2 → 3.0.2, and the two old skills are removed
(`livekit-agents` and `livekit-simulations`, in `~/.agents/skills/` and their shortcuts in `~/.claude/skills/`).

**Not touched:** Maya's code. `GLOSSARY.md` also stays, unless you say to delete it.

## Order of work

**You first:** open Docker Desktop. It is off right now, and 4 tests need it.

1. **Before.** Start the stack and run all 35 test functions on the old versions. Save the results, the voice speed and the first-word time.
   If something already fails here, we stop and look. It is not the upgrade's fault.
2. **Agents library.**
   - Edit the main `pyproject.toml`.
   - `uv lock` with `--upgrade-package` for these 6 only: `livekit`, `livekit-agents`, `livekit-api`, `livekit-protocol`,
     `livekit-plugins-deepgram`, `livekit-plugins-openai`.
   - Check the `uv.lock` changes: only those 6 moved. Then `uv sync`.
   - `docker compose up -d --build dental_receptionist`, and check the version *inside* the container is 1.9.7.
   - Run all tests, with the **old server** still running.
3. **Server.** Change the image version, `docker compose up -d`, wait for `healthy`. The log must say `1.14.1`. Run all tests again.
4. **`lk` tool.** `brew update && brew upgrade livekit-cli`.
   - Try the 3 local commands from the docs (they carry their own key): make a token, send the demo bot into a room, and make a token that calls Maya.
   - **You** run `lk cloud auth` and sign in through the browser.
   - Then try the one Cloud command (make a token for the Cloud project).
5. **Skills.**
   - Remove the 2 old skills. I looked inside: 7 files, all from LiveKit, all with the same date, so nothing of yours is in them.
   - `lk skills install --agent claude-code --skip-mcp` in this repo. Check that `.mcp.json` did not change and `lk skills list` shows 10.
   - The new skills load when you start your next chat.
6. **Docs.** Fix `README.md`, `CLAUDE.md` and `/new-spec`.
7. **After.** Final full test run. Paste the real output below. Status → `Built`.
8. **You** call Maya on the local server. If you are happy: Status → `Tested`, update the recap and log, and I give you the commit message.

## Risks

| What could go wrong                    | What we do                                                                                                                                     |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| A test fails after one step            | Stop at that step. We know which upgrade did it. Read its release notes, then fix or undo                                                      |
| We need to undo the library or server  | `git restore pyproject.toml uv.lock docker-compose.yml`, then `uv sync` and rebuild. All three are unchanged in Git today, so this is safe |
| We need to undo `lk`                 | Harder. LiveKit's GitHub releases page has old versions to download. That's why it comes after steps 2 and 3                                   |
| The voice speed test fails by bad luck | It did once before. Run it 2 more times. Blame the upgrade only if it keeps failing                                                            |
| `lk` 3 ignores our local key         | The docs say `--api-key` still wins. If not, we add `--legacy-auth` to the command in the docs                                             |
| `lk` finds another `lk` first      | Check `which lk` and `lk --version` after the upgrade                                                                                      |

## Proof (how we know it works)

- **Tests:** no new tests. The 35 we have are the check, because Maya must stay the same. They run 4 times: before, after step 2, after step 3, and at the end.
- **Same result needed each time:** everything passes and **nothing is skipped**. A skipped test proves nothing here.
- **How we run them:** in groups at the same time, to save waiting. The voice speed test runs **alone** afterwards, because other work could slow it down.

  ```bash
  # Group 1: hooks, call logger, ears        Group 2: server and joining a room
  # Group 3 and 4: Maya's behaviour, half each
  uv run pytest tests/test_hooks.py agents/dental_receptionist/tests/test_call_logger.py agents/dental_receptionist/tests/test_dental_stt.py
  uv run pytest tests/test_livekit_server.py agents/dental_receptionist/tests/test_dental_joins_room.py
  uv run pytest agents/dental_receptionist/tests/test_dental_behavior.py -k "<first half>"
  uv run pytest agents/dental_receptionist/tests/test_dental_behavior.py -k "not (<first half>)"
  # then, alone:
  uv run pytest agents/dental_receptionist/tests/test_dental_voice_speed.py
  ```
- **Final run:** one plain `uv run pytest`, so we have one clean result to paste.
- **Versions:** `uv.lock`, the container, the server log and `lk --version` all show the new numbers.
- **Manual check (you):** call Maya with a new room name. Ask about the hours, ask to book, then say goodbye.

  ```bash
  lk token create --url ws://localhost:7880 --api-key devkey --api-secret secret \
    --join --room upgrade-test-1 --identity patient \
    --agent dental-receptionist --open meet --valid-for 1h
  ```
- **Nice to have:** try `lk agent debugger` once, and compare the speed numbers before and after.

## After building (filled in at the end)

- **Before (old versions: Agents 1.8.13, livekit-api 1.2.3), 2026-12-31.** pytest counts 51 tests, because some of the 35 functions run with several inputs.

  ```text
  hooks + call logger + ears:   36 passed in 15.90s
  Maya's behaviour, half 1:      5 passed, 5 deselected in 32.26s
  Maya's behaviour, half 2:      5 passed, 5 deselected in 29.77s
  voice speed (alone):           1 passed in 12.37s
    tries: 1.31s/1.5x, 0.78s/1.6x, 0.90s/1.5x -> middle: first sound 0.90s, 1.5x real time
  server + joining a room:       4 passed in 1.18s
  ```
- **After step 2 (Agents 1.9.7, livekit-api 2.1.0, old server).** Only the 6 planned packages moved.

  ```text
  hooks + call logger + ears:   36 passed in 11.48s
  Maya's behaviour, half 1:      5 passed, 5 deselected in 29.75s
  Maya's behaviour, half 2:      1 failed, 4 passed, 5 deselected in 30.07s   <- test_steers_off_topic_back, see below
  server + joining a room:       4 passed in 1.20s
  voice speed (alone):           1 passed in 12.18s   (first sound 0.86s, 1.5x real time)
  ```

- **The failed test is a wording mistake in the test, not the upgrade.** The test says "no team name". When Maya said
  "Bright Smile Dental", the judge took the clinic for a team. We gave the judge that exact sentence 20 times on each version:
  it said no **20 of 20 times on the old version too**. The judge's code is the same in both versions.
  So the test passes only when Maya happens not to say the clinic's name.

- **After step 3 (server v1.14.1).** Healthy, no warnings, and the agent registered.

  ```text
  server + joining a room:       4 passed in 1.18s
  hooks + call logger + ears:   36 passed in 9.04s
  Maya's behaviour, 3 groups:    3 passed / 3 passed / 4 passed
  voice speed (alone):           1 passed in 11.77s   (first sound 0.83s, 1.6x real time)
  ```

- **After step 4 (`lk` 3.0.2).** The local commands from the docs work: a join token, a token that calls Maya, and the demo bot.
  **Not tested:** the one Cloud command in the dental README. It needs a browser sign-in (`lk cloud auth`), and local work doesn't.
  We test it when we first use Cloud (chapter 8).
- **After step 5 (skills).** 2 old skills removed, 10 new ones in `.claude/skills/`. `.mcp.json` did not change.
- **Real sound check.** A small test caller joined a new local room and listened: 3.3 s of voice, and the words
  "Hello, this is Maya from Bright Smile Dental. How can I help you today?"

- **Final test output (all new versions).** 50 of 51 passed the first time. The voice speed test missed its 1 s limit by 0.03 s,
  then passed 2 out of 2 repeat runs. Nothing was skipped.

  ```text
  hooks, server, logger, ears, joining:   40 passed in 11.42s
  Maya's behaviour, group 1:               3 passed, 7 deselected in 18.84s
  Maya's behaviour, group 2:               3 passed, 7 deselected in 20.50s
  Maya's behaviour, group 3:               4 passed, 6 deselected in 24.63s
  voice speed, first run:                  1 failed in 12.85s   (first sound 1.03s, limit 1.00s)
  ```

  Voice speed again, old and new versions taking turns on the same network:

  ```text
  OLD  first sound 0.90s  passed        NEW  first sound 0.91s  passed
  OLD  first sound 0.86s  passed        NEW  first sound 0.78s  passed
  ```

- What we changed from the plan, and why:
  - The final run was done in groups, not as one `uv run pytest`. Same 51 tests, less waiting.
  - `test_steers_off_topic_back` can still fail by luck, because its wording is not fixed yet. It needs its own small dental plan.
  - We added a line to `CLAUDE.md`: Maya only speaks when someone in the room is listening. The demo bot doesn't listen.
  - Homebrew built `lk` from source, which took several minutes. The old 2.18.2 copy is still on the Mac, in case we need it.
- **Closed by the user on 2026-12-31:** "Yes, mark it tested". `GLOSSARY.md` was deleted at the same time, and its useful words moved to `RECAP.md`.
