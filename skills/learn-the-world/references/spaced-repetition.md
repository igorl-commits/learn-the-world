# Spaced repetition

Spaced repetition reviews a topic just before it would be forgotten. Each successful review moves the topic to a longer interval.

## Default review ladder

```text
1 day → 3 days → 7 days → 14 days → 30 days → 90 days
```

- `interval_index` starts at `0` (1 day) when a topic is first taught.
- The ladder is customizable. Store it in `settings.ladder_days`.
- After the last step, a topic that scores ≥ 80% stays at the last step and is marked `mastered`.

## Scoring rules

Score = correct answers ÷ total questions × 100.

| Score | Interval change | Extra action |
| --- | --- | --- |
| ≥ 80% | Advance one step | Clear `weak_subtopics` that were answered correctly |
| 60–79% | Repeat the current step | None |
| < 60% | Step back one step (minimum index 0) | Add missed subtopics to `weak_subtopics`; schedule a targeted refresher lesson |

Set `next_review_at` = quiz date + `ladder_days[interval_index]` days, using the index **after** the change.

## Streaks

- A streak day is any local day with at least one completed lesson or quiz.
- `streak.current_days` increases by 1 when the previous streak day was yesterday, resets to 1 after a gap, and stays the same on a second activity the same day.
- `streak.best_days` keeps the highest value of `streak.current_days`.

Level tracking and adaptation live in the per-path `progress` object, described in `adaptive-progress.md`. A state file with `"version": 1` is migrated as described there.

## State schema: `~/.learn-the-world/state.json`

```json
{
  "version": 2,
  "created_at": "2026-12-25T10:00:00+00:00",
  "updated_at": "2026-12-25T10:00:00+00:00",
  "timezone": "Europe/Dublin",
  "settings": {
    "cadence": {
      "lessons": "daily",
      "quizzes": "due-reviews",
      "lesson_time": "09:00"
    },
    "quiz_size": 5,
    "ladder_days": [1, 3, 7, 14, 30, 90],
    "delivery": "auto",
    "routines": {
      "lessons": null,
      "reviews": null
    }
  },
  "active_path": "electrician",
  "paths": [
    {
      "id": "electrician",
      "title": "Electrician",
      "custom": false,
      "tiers": {
        "foundations": ["electrical-safety-loto", "ohms-law"],
        "intermediate": ["three-phase-power"],
        "applied": ["load-calculation"]
      }
    }
  ],
  "topics": [
    {
      "id": "ohms-law",
      "title": "Ohm's law",
      "path_id": "electrician",
      "tier": "foundations",
      "status": "learning",
      "interval_index": 0,
      "next_review_at": "2026-12-26",
      "weak_subtopics": [],
      "lessons": [
        {
          "title": "Ohm's law",
          "slug": "ohms-law",
          "link": "lessons/ohms-law.md",
          "delivered_at": "2026-12-25T09:00:00+00:00",
          "kind": "lesson"
        }
      ],
      "history": [
        {
          "at": "2026-12-26T09:05:00+00:00",
          "kind": "quiz",
          "questions": 5,
          "correct": 4,
          "score_pct": 80,
          "interval_index_before": 0,
          "interval_index_after": 1,
          "missed_subtopics": ["power formula"]
        }
      ]
    }
  ],
  "progress": {
    "electrician": {
      "current_level": "beginner",
      "starting_level": "beginner"
    }
  },
  "streak": {
    "current_days": 1,
    "best_days": 1,
    "last_activity_date": "2026-12-25"
  }
}
```

### Field notes

- `settings.cadence.lessons`: `hourly`, `daily`, `every-<N>-days`, `weekly`, or `on-demand`.
- `settings.cadence.quizzes`: a cadence string, or `due-reviews` to quiz when reviews come due.
- `settings.quiz_size`: integer 1–20, default 5.
- `settings.delivery`: `auto`, `page` (Grok Bot), or `file` (Cursor).
- `settings.routines`: routine identifiers in Grok Bot, or `null`.
- `active_path`: a path id, or `null` when the user studies custom topics only.
- `topics[].status`: `new`, `learning`, `review`, or `mastered`.
- `topics[].lessons[].link`: a Page link in Grok Bot, or a file path in Cursor.
- `topics[].lessons[].kind`: `lesson` or `refresher`.
- `topics[].next_review_at`: local date (`YYYY-MM-DD`), or `null` before the first lesson.
- Custom topics use `"path_id": null`.
- `progress`: per-path learner progress. The full schema is in `adaptive-progress.md`. The example above shows only the level fields.
