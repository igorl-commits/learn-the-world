---
name: learn-status
description: Show a compact Learn the World progress summary — active path or topics, lessons completed, due reviews, next review, and mastery streaks.
---

Follow the **Progress and mastery** workflow in the `learn-the-world` skill (`skills/learn-the-world/SKILL.md`).

Read `~/.learn-the-world/state.json` and show, in at most about 8 lines:

1. Active path or topics, and current tier.
2. Lessons completed.
3. Reviews due today.
4. Next scheduled review.
5. Mastery and streaks.

If no state exists, say so in one line and offer `/learn-setup`.
