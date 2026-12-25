---
name: learn-setup
description: Set up or change the Learn the World academy — topics or career path, lesson cadence, quiz cadence and size, and spaced-repetition ladder.
---

Follow the **Onboarding** workflow in the `learn-the-world` skill (`skills/learn-the-world/SKILL.md`).

1. Read `~/.learn-the-world/state.json` if it exists.
2. Ask for anything missing: topics or a path from `references/paths.md`, lesson cadence, quiz cadence and quiz size, and spaced-repetition mode.
3. Save the setup to `~/.learn-the-world/state.json`.
4. In Grok Bot, offer to create scheduled routines for lessons and due reviews.
5. Confirm the setup in at most 3 lines.

Arguments after the command, if any, are the user's setup choices.
