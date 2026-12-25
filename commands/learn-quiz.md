---
name: learn-quiz
description: Run a Learn the World quiz with the configured number of questions, grade it, update spaced-repetition intervals, and adapt the learner's level from progress.
---

Follow the **Custom-sized quizzes** workflow in the `learn-the-world` skill (`skills/learn-the-world/SKILL.md`).

1. Read the state and the path's `progress` record. If no state exists, run onboarding first. If `current_level` is missing, ask the mandatory starting-level question first.
2. Use the question count given in the request, else `quiz_size` from the state (default 5).
3. Mix active-recall multiple-choice questions and short applied scenarios, focused on due reviews. Match difficulty to `current_level`, add edge-case questions when `adaptation` is `accelerate`, and cover `weak_concepts` when any exist.
4. In Grok Bot, use interactive question cards for 1–5 questions, or a linked quiz Page for larger quizzes. In Cursor, ask in chat or write a quiz file and link it.
5. Grade the answers and explain each miss in 1–2 lines.
6. Update intervals per `references/spaced-repetition.md`: ≥ 80% advances, 60–79% repeats, < 60% steps back and flags weak subtopics.
7. Update progress per `references/adaptive-progress.md`: append the score and date to `quiz_history`; update `mastered_concepts`, `weak_concepts`, `consecutive_high_scores`, `streak`, and `next_review_due`.
   - ≥ 85% on 2 consecutive quizzes: deepen upcoming lessons, skip redundant basics, add harder edge cases, and raise `current_level` by one.
   - < 70%, or the same concept missed twice: tighten the review to 1 day and queue a short remediation on `weak_concepts` before advancing.
   - "too easy", "too hard", or a named level: update `current_level` immediately.
8. Reply with the score, the misses, the next review date, and any level change or queued remediation.

Arguments after the command, if any, set the question count or the topic.
