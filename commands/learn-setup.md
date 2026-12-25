---
name: learn-setup
description: Set up or change the Learn the World academy — topics or career path, mandatory starting level, lesson cadence, quiz cadence and size, and spaced-repetition ladder.
---

Follow the **Onboarding** workflow in the `learn-the-world` skill (`skills/learn-the-world/SKILL.md`) and the levels in `skills/learn-the-world/references/adaptive-progress.md`.

1. Read `~/.learn-the-world/state.json` if it exists.
2. **Mandatory:** ask the user's **starting level** before picking or generating Lesson 1: **Beginner** (starting from scratch), **Foundations** (knows some basics), **Intermediate** (practicing, wants deeper models and edge cases), **Advanced** (frontier or specialist depth), or **Not sure** for an optional 3-question placement diagnostic. Never assume a default level.
3. Ask for anything else missing: topics or a path from `references/paths.md`, lesson cadence, quiz cadence and quiz size, and spaced-repetition mode.
4. Save the setup and the path's `progress` record (`current_level`, `starting_level`, `level_source`) to `~/.learn-the-world/state.json`.
5. In Grok Bot, offer to create scheduled routines for lessons and due reviews.
6. Confirm the setup, including the starting level, in at most 3 lines.

Arguments after the command, if any, are the user's setup choices.
