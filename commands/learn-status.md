---
name: learn-status
description: Show a compact Learn the World progress summary — active path or topics, current level, lessons completed, quiz history, weak concepts, due reviews, next review, and streaks.
---

Follow the **Progress and mastery** workflow in the `learn-the-world` skill (`skills/learn-the-world/SKILL.md`).

Read `~/.learn-the-world/state.json`, including each path's `progress` record from `references/adaptive-progress.md`, and show, in at most about 8 lines:

1. Active path or topics, current tier, and `current_level`.
2. Lessons completed (`completed_lessons`).
3. Recent quiz scores (`quiz_history`) and `consecutive_high_scores`.
4. Mastered and weak concepts, and any pending remediation.
5. Reviews due today, and `next_review_due`.
6. Adaptation mode and streaks.

If the user says "too easy", "too hard", or names a level, update `current_level` immediately and confirm it in one line.

If no state exists, say so in one line and offer `/learn-setup`.
