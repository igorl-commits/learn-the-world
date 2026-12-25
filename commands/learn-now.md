---
name: learn-now
description: Deliver the next Learn the World lesson as a Page (Grok Bot) or Markdown file (Cursor), and post only a 1-line summary with a link in chat.
---

Follow the **Lesson delivery** workflow in the `learn-the-world` skill (`skills/learn-the-world/SKILL.md`).

1. If no state exists, run onboarding first.
2. Pick the topic: the one named in the request, else the oldest due review, else the next syllabus item.
3. Write the full lesson (core concepts, mental model, worked examples, real-world application, key takeaways) to a Page in Grok Bot, or to `~/.learn-the-world/lessons/<slug>.md` in Cursor.
4. End every lesson with the two mandatory sections from `references/fact-check-rubric.md`: **Sources & Credibility** (verified links only, never fabricated URLs, each with a 1–10 credibility score and reason) and **Brutal Fact-Check** (key-claim verdicts, myths, analogies that break down, outdated rules, expert disagreement).
5. Post only one line in chat: a short summary and the link to open the lesson. Never paste the lesson body into chat.
6. Update the lesson record and the next review date in `~/.learn-the-world/state.json`.

Arguments after the command, if any, name the topic to study.
