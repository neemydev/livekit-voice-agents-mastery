# LiveKit Academy — Course Tracker

Course home: https://www.livekit-academy.com/courses
Each course link is `https://www.livekit-academy.com/courses/<slug>`.

Mark `[x]` when a course is done. Add the spec number we built for it, if any.

## Track 0: Understanding LiveKit
- [ ] LiveKit Architecture — `livekit-architecture` (in progress: concepts covered, built spec `infra/001`)
- [ ] Competitive Landscape — `competitive-landscape`

## Track 1: Foundations
- [ ] Voice AI Foundations — `voice-ai-foundations` (in progress: chapters 1-4 of 13 done, built specs `dental_receptionist/001`-`004`)
- [ ] Agent Frontends — `your-first-frontend`
- [ ] Connect to the Phone Network — `connect-to-phones`

## Track 2: Agent Architecture
- [ ] Tools, Tasks & Workflows — `tools-tasks-workflows`
- [ ] Turn Detection & Conversation Quality — `turn-detection`
- [ ] Pipeline Nodes, Hooks & Custom Logic — `pipeline-nodes`
- [ ] Realtime Models vs Pipelines — `realtime-vs-pipeline`

## Track 3: Telephony & Enterprise
- [ ] Production Telephony Patterns — `production-telephony`
- [ ] AI-Powered Contact Centers — `contact-center`

## Track 4: Frontends & Multimodal
- [ ] Multimodal Agents — `multimodal-agents`
- [ ] Physical AI: Voice on Hardware — `physical-ai`

## Track 5: Production & Operations
- [ ] Testing & Evaluation — `testing-evaluation`
- [ ] Deploy, Monitor & Scale — `deploy-monitor-scale`
- [ ] Self-Hosting LiveKit — `self-hosting`

## Track 6: Integration Deep Dives
- [ ] RAG for Voice Agents — `rag-external-data`
- [ ] LangChain & LangGraph — `langchain-langgraph`
- [ ] Provider Selection Guide — `choosing-ai-stack`

## Track 7: LiveKit Expert Certification
- [ ] LiveKit Expert Certification — `livekit-certification`

---

# New from LiveKit (not named in the course outline)

From the LiveKit emails and docs, checked 2026-12-31. The course outline doesn't mention these
by name, so we add them ourselves, next to the chapter where they fit.
"Ch." = a chapter of Voice AI Foundations.

**Now, before ch. 5**
- [x] Upgrade Agents, server, `lk` and skills — spec `infra/002` (2026-12-31)

**With ch. 5-6 (tools, booking)**
- [ ] Ready-made tasks that collect a name and a phone number — [docs](https://docs.livekit.io/agents/prebuilt/tasks.md)

**With ch. 8 (testing)**
- [ ] Simulations: a fake caller has a whole conversation with Maya, and a judge says pass or fail.
      Needs LiveKit Cloud — [docs](https://docs.livekit.io/testing/simulations.md)
- [ ] Run our tests on GitHub by themselves — [docs](https://docs.livekit.io/testing/simulations/ci.md)
- [ ] Decision guardrails (beta): a second small model checks each turn and can block a bad reply —
      [docs](https://docs.livekit.io/agents/logic/decisions.md)

**With ch. 12 (deploy to Cloud)**
- [ ] Agent insights: recordings, transcripts and timing of real calls. Needs LiveKit Cloud —
      [docs](https://docs.livekit.io/testing/observability/insights.md)
- [ ] LiveKit Cloud MCP: Claude can read transcripts and eval results — [docs](https://docs.livekit.io/reference/api.md)
- [ ] Agent Evals: score real calls against our rules. Needs insights first — [docs](https://docs.livekit.io/testing/evals.md)

**With ch. 13 (polish)**
- [ ] Backup models, if a provider stops answering — [docs](https://docs.livekit.io/agents/logic/fallback-strategies.md)

**With later projects**
- [ ] Healthcare: remove personal details from transcripts — [docs](https://docs.livekit.io/testing/observability/pii-redaction.md)
- [ ] Contact center: detect voicemail and phone menus on outgoing calls —
      [docs](https://docs.livekit.io/telephony/features/answering-machine-detection.md)

**Later**
- [ ] Agents 2.0: launches at LiveKit DevDay, 2027-01-14. Read the upgrade notes first, then write a spec.

---

# Side course: Anthropic — The AI-native SDLC playbook

Course: https://academy.claude.com/courses/ai-native-sdlc-playbook
Article: https://claude.com/resources/articles/the-ai-native-sdlc-playbook
This is the workflow this project uses (see `specs/README.md`).

- [ ] Read the whole playbook
- [x] Adopted in this project: intent → spec → plan, plan mode, feedback loop, hooks as gates (2026-11-19)
- [ ] Later: continuous evals (with LiveKit "Testing & Evaluation")
- [ ] Later: review gate + deploy gate (with LiveKit "Deploy, Monitor & Scale")
