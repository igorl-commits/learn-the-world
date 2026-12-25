---
name: learn-now
description: Deliver the next Learn the World lesson, adapted to the learner's level and progress, as a Page (Grok Bot) or Markdown file (Cursor), and post only a 1-line summary with a link in chat.
---

Follow the **Lesson delivery** workflow in the `learn-the-world` skill (`skills/learn-the-world/SKILL.md`).

1. If no state exists, run onboarding first. Read the path's `progress` record in `~/.learn-the-world/state.json`.
2. If `current_level` is missing, ask the mandatory starting-level question and wait. Do not deliver Lesson 1 before the level is known.
3. If the user says "too easy", "too hard", or names a level, update `current_level` immediately per `references/adaptive-progress.md`.
4. Pick the topic: the one named in the request, else a pending remediation on `weak_concepts`, else the oldest due review, else the next syllabus item for `current_level`.
5. Match depth, vocabulary, and starting module to `current_level`. When `adaptation` is `accelerate`, deepen the lesson and skip redundant basics (never safety basics).
6. Write the full lesson (core concepts, mental model, worked examples, real-world application, key takeaways) to a Page in Grok Bot, or to `~/.learn-the-world/lessons/<slug>.md` in Cursor.
7. When a visual helps, include at least one visual aid: a clean kit `<Diagram>`, a chart, or a lightweight interactive SVG or animation. Follow `references/visual-learning.md`.
8. Add **Watch & See** with 1–3 verified video or clip links (YouTube, X/Twitter, animations, university lectures), each with a 1-line "why watch" note, format, duration when known, and a credibility score and tier. Never fabricate URLs. Omit the section if none pass.
9. End every lesson with the two mandatory sections from `references/fact-check-rubric.md`: **Sources & Credibility** (verified links only, never fabricated URLs, each with a 1–10 credibility score and reason) and **Brutal Fact-Check** (key-claim verdicts, myths, analogies that break down, outdated rules, expert disagreement).
10. Post only one line in chat: a short summary and the link to open the lesson. Never paste the lesson body into chat.
11. Update the lesson record, the next review date, and the path's progress (`completed_lessons`, `streak`, `next_review_due`) in `~/.learn-the-world/state.json`.

Arguments after the command, if any, name the topic to study.
