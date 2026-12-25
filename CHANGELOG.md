# Changelog

## 1.1.0 — 2026-12-25

- **Mandatory starting level:** `/learn-setup` asks for the starting level before Lesson 1: Beginner, Foundations, Intermediate, Advanced, or an optional 3-question placement check. Lesson 1's depth, vocabulary, and starting module match that level.
- **Progress tracking and adaptive difficulty:** new `skills/learn-the-world/references/adaptive-progress.md` defines the per-path progress schema (`current_level`, `completed_lessons`, `quiz_history`, `mastered_concepts`, `weak_concepts`, `consecutive_high_scores`, `streak`, `next_review_due`) and the rules to level up (≥ 85% on 2 consecutive quizzes, or a perfect placement), slow down (< 70%, or the same concept missed twice), and recalibrate at once on "too easy", "too hard", or a named level.
- `/learn-now`, `/learn-quiz`, and `/learn-status` read and update the progress state.
- State schema version 2, with migration from version 1. Existing learners are asked for their starting level before the next lesson.
- **Visual aids:** lessons include at least one diagram, chart, or lightweight interactive SVG or animation when it helps comprehension.
- **Watch & See:** 1–3 verified video or clip links (YouTube, X/Twitter, animations, university lectures) per lesson, each with a "why watch" note, format, duration when known, and a credibility score. Rules are in `skills/learn-the-world/references/visual-learning.md`.

## 1.0.0 — 2026-12-25

- Initial release.
- Skill `skills/learn-the-world/SKILL.md`: onboarding, Page-based micro-lessons with 1-line chat links, custom-sized quizzes, and progress summaries.
- Curated 3-tier paths in `skills/learn-the-world/references/paths.md`: Electrician, Surgeon (Medical Foundations), Astronaut (Spaceflight Engineering), AI & Systems Engineering, Personal Finance & Economics, and Build Your Own Path.
- Spaced-repetition ladder (1 → 3 → 7 → 14 → 30 → 90 days), scoring rules, and state schema in `skills/learn-the-world/references/spaced-repetition.md`.
- Every lesson ends with **Sources & Credibility** (verified links, 1–10 credibility scores) and **Brutal Fact-Check**, defined in `skills/learn-the-world/references/fact-check-rubric.md`.
- Commands: `/learn-setup`, `/learn-now`, `/learn-quiz`, `/learn-status`.
- Licensed under MITNC-1.0.
