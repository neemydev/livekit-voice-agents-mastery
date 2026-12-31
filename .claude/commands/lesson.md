---
description: Read and explain a course lesson (LiveKit Academy or Claude Academy)
argument-hint: <course slug, lesson name, or link>
---

The user wants help with this lesson: $ARGUMENTS

1. Find the page. The course list is in `progress/course-tracker.md`.
   - LiveKit Academy pages: `https://www.livekit-academy.com/courses/<slug>`
   - Claude Academy SDLC playbook: `https://academy.claude.com/courses/ai-native-sdlc-playbook/<lesson>`
2. Read it. For LiveKit, check technical details against the `livekit-docs` MCP server, because the course may be older than the docs.
3. Explain it as an instructor, in simple words: the main idea, why it matters, a small example.
4. Suggest one small hands-on task the user can do in this project.
5. When the user has finished the lesson (and the spec it led to, if any), add its section to `RECAP.md`
   and update "Start here". The rules are in CLAUDE.md, "Recap".
