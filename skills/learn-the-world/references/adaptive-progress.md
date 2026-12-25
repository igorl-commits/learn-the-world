# Adaptive progress

The academy asks for the learner's starting level before the first lesson. It then tracks progress per path and adapts lesson depth, starting module, and review timing.

Progress lives in the `progress` object of `~/.learn-the-world/state.json`. The review ladder and interval scoring stay in `spaced-repetition.md`. This file adds level tracking on top of them.

## Levels

| Level | Id | Meaning | Lesson 1 starts at | Depth and vocabulary |
| --- | --- | --- | --- | --- |
| Beginner | `beginner` | Starting from scratch | First unit of Tier 1 (Foundations) | Plain words. Define every term. One idea per step. Simple worked examples. |
| Foundations | `foundations` | Knows some basics | Tier 1 (Foundations), skipping units the learner already shows they know | Short refresh of basics, then standard terms with brief definitions. |
| Intermediate | `intermediate` | Practicing, wants deeper models and edge cases | First unit of Tier 2 (Intermediate) | Assume basic vocabulary. Deeper models, comparisons, and common edge cases. |
| Advanced | `advanced` | Frontier or specialist depth | First unit of Tier 3 (Applied Mastery) | Specialist vocabulary. Trade-offs, failure modes, edge cases, and current debates. |

Level order, low to high: `beginner` → `foundations` → `intermediate` → `advanced`.

Safety basics are never skipped, at any level.

## Mandatory starting-level question

Ask this before picking or generating Lesson 1, for every new path:

> What is your starting level for <path>?
> 1. **Beginner** — starting from scratch
> 2. **Foundations** — I know some basics
> 3. **Intermediate** — I practice this and want deeper models and edge cases
> 4. **Advanced** — frontier or specialist depth
> 5. **Not sure** — give me a 3-question placement check

Rules:

- Do not pick a default level. If the user skips the question, ask again before Lesson 1.
- If the user names a level in the same message as the setup, record it and do not ask again.
- Store the answer in `progress.<path_id>.current_level` and `starting_level`, with `level_source` set to `user` or `placement`.

### Placement diagnostic (optional, only when the user is not sure)

1. Ask 3 short questions on the chosen path: one basic, one intermediate, one advanced or edge-case.
2. Do not show answers before the user responds.
3. Map the score:

| Correct | Level |
| --- | --- |
| 0 | Beginner |
| 1 | Foundations |
| 2 | Intermediate |
| 3 | Advanced |

4. Record the result in `placement` (`at`, `questions`, `correct`, `assigned_level`).
5. A perfect 3/3 also counts as acing placement: start at Advanced and apply the accelerate rules to the first lessons.
6. Tell the user the assigned level in one line. The user can override it at any time.

## Progress schema (per path)

`progress` is keyed by path id. Custom topics that belong to no path use the key `custom`.

```json
{
  "progress": {
    "electrician": {
      "current_level": "beginner",
      "starting_level": "beginner",
      "level_source": "user",
      "placement": null,
      "completed_lessons": [
        {
          "slug": "ohms-law",
          "title": "Ohm's law",
          "kind": "lesson",
          "level": "beginner",
          "delivered_at": "2026-12-25T09:00:00+00:00"
        }
      ],
      "quiz_history": [
        {
          "at": "2026-12-26T09:05:00+00:00",
          "topic_id": "ohms-law",
          "questions": 5,
          "correct": 4,
          "score_pct": 80,
          "missed_concepts": ["power formula"],
          "level": "beginner"
        }
      ],
      "mastered_concepts": [],
      "weak_concepts": [
        { "concept": "power formula", "misses": 1, "last_missed_at": "2026-12-26" }
      ],
      "consecutive_high_scores": 0,
      "streak": {
        "current_days": 1,
        "best_days": 1,
        "last_activity_date": "2026-12-25"
      },
      "next_review_due": "2026-12-26",
      "pending_remediation": [],
      "adaptation": "steady",
      "level_history": [
        {
          "at": "2026-12-25T08:55:00+00:00",
          "from": null,
          "to": "beginner",
          "reason": "starting level chosen by user"
        }
      ]
    }
  }
}
```

### Field notes

- `current_level`: `beginner`, `foundations`, `intermediate`, or `advanced`. `null` means the starting level was not asked yet.
- `level_source`: `user`, `placement`, `adaptive`, or `manual`.
- `completed_lessons[].kind`: `lesson`, `refresher`, or `remediation`.
- `quiz_history`: every graded quiz on this path, with score and date. Placement answers go in `placement`, not here.
- `mastered_concepts`: concepts answered correctly in the latest quiz that covered them, or topics marked `mastered` by the ladder.
- `weak_concepts[].misses`: total misses of that concept on this path.
- `consecutive_high_scores`: number of consecutive quizzes on this path with `score_pct` ≥ 85.
- `streak`: activity streak for this path. A streak day is a local day with at least one completed lesson or quiz on the path. Same counting rules as the global streak in `spaced-repetition.md`.
- `next_review_due`: earliest `next_review_at` among the path's topics, or `null`.
- `pending_remediation`: weak concepts that must get a short remediation before the path advances.
- `adaptation`: `accelerate`, `steady`, or `reinforce`. It describes the mode for the next lesson.
- `level_history`: every level change, with the reason.

## Adaptation rules

Apply these after every graded quiz, and whenever the user gives feedback about difficulty.

### Accelerate / level up

Trigger: `score_pct` ≥ 85 on 2 consecutive quizzes on the path, or acing placement (3/3).

1. Set `adaptation` to `accelerate`.
2. Deepen upcoming lessons: more precise models, harder edge-case questions in **Check yourself** and quizzes.
3. Skip redundant basics the quiz history shows the learner already knows. Never skip safety basics.
4. If `current_level` is not `advanced`, raise it by one level, set `level_source` to `adaptive`, and append to `level_history`.
5. Tell the user about the level-up in one line in the quiz reply. If the user declines, restore the previous level.
6. Reset `consecutive_high_scores` to 0 after a level-up.

A quiz below 85% resets `consecutive_high_scores` to 0.

### Reinforce / slow down

Trigger: `score_pct` < 70%, or the same concept missed twice (`weak_concepts[].misses` ≥ 2).

1. Set `adaptation` to `reinforce`.
2. Tighten the review interval: set the topic's `next_review_at` to the quiz date plus 1 day, unless the ladder already schedules it sooner.
3. Add the missed concepts to `pending_remediation` and `weak_concepts`.
4. Before advancing to the next syllabus item, deliver a short focused remediation or prerequisite recap that targets `pending_remediation`. Keep it shorter than a normal lesson, and keep the mandatory **Sources & Credibility** and **Brutal Fact-Check** sections.
5. Remove a concept from `pending_remediation` and `weak_concepts` after the learner answers it correctly in a later quiz.
6. Do not lower `current_level` automatically. Lower it only when the user says the material is too hard or names a lower level.

### Steady

Any other result: keep `adaptation` as `steady` and continue at `current_level`. A score from 70% to 84% resets `consecutive_high_scores` to 0.

### Instant manual recalibration

If the user says "too easy", "too hard", or names a level mid-path, update `current_level` before the next lesson:

| User says | Change |
| --- | --- |
| "too easy" | Raise `current_level` by one level (maximum `advanced`). Apply accelerate rules. |
| "too hard" | Lower `current_level` by one level (minimum `beginner`). Apply reinforce rules to the next lesson. |
| A level name | Set `current_level` to that level. |

Set `level_source` to `manual`, append to `level_history`, save the state, and adapt the next lesson. Confirm the new level in one line.

## Interaction with spaced repetition

- Interval scoring in `spaced-repetition.md` still decides each topic's review interval: ≥ 80% advances, 60–79% repeats, < 60% steps back.
- Level adaptation is a separate layer. It decides lesson depth, skipped basics, question difficulty, and remediation.
- When reinforce applies, the tightened 1-day review overrides a longer interval from the ladder.

## Migration from state version 1

- If `progress` is missing, create it for each path in `paths` and for `custom` when custom topics exist.
- Leave `current_level` as `null`. Before the next lesson, ask the mandatory starting-level question.
- Fill `completed_lessons` and `quiz_history` from the existing topic `lessons` and `history` records.
- Set the state `version` to 2.
