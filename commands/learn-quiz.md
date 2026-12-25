---
name: learn-quiz
description: Run a Learn the World quiz with the configured number of questions, grade it, and update spaced-repetition intervals.
---

Follow the **Custom-sized quizzes** workflow in the `learn-the-world` skill (`skills/learn-the-world/SKILL.md`).

1. Use the question count given in the request, else `quiz_size` from the state (default 5).
2. Mix active-recall multiple-choice questions and short applied scenarios, focused on due reviews.
3. In Grok Bot, use interactive question cards for 1–5 questions, or a linked quiz Page for larger quizzes. In Cursor, ask in chat or write a quiz file and link it.
4. Grade the answers and explain each miss in 1–2 lines.
5. Update intervals per `references/spaced-repetition.md`: ≥ 80% advances, 60–79% repeats, < 60% steps back and flags weak subtopics.
6. Reply with the score, the misses, and the next review date.

Arguments after the command, if any, set the question count or the topic.
