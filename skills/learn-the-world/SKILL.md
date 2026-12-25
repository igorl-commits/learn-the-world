---
name: learn-the-world
description: Run a personal virtual academy. Use when the user wants to learn topics or a career path (electrician, surgeon, astronaut, AI engineering, finance, or custom) on a schedule, asks for a lesson, a quiz, a review, or learning progress, or runs /learn-setup, /learn-now, /learn-quiz, or /learn-status. Asks for the learner's starting level first, tracks progress per path, and adapts lesson depth to it. Delivers each lesson as a Page or file and posts only a 1-line summary plus a link in chat. Lessons include visual aids when they help, and a verified Watch & See video section. Every lesson ends with verified sources and credibility scores plus a brutal fact-check.
---

# Learn the World

A personal virtual academy. The user picks topics or a career path, a **starting level**, a lesson cadence, a quiz cadence and size, and a spaced-repetition ladder. The assistant then sends short lessons at that level, runs quizzes, tracks progress, adapts difficulty, and schedules reviews.

**Chat rule for every lesson and quiz: never paste the lesson body into chat.** Put the content in a Page (Grok Bot) or a Markdown file (Cursor), then post one line with a link.

State lives in `~/.learn-the-world/state.json`. Lessons live in `~/.learn-the-world/lessons/`.

References:

- `references/paths.md` — curated 3-tier syllabi and the Build Your Own template.
- `references/spaced-repetition.md` — review ladder, scoring rules, and the state schema.
- `references/fact-check-rubric.md` — mandatory lesson-ending sections: sources with credibility scores, and the brutal fact-check.
- `references/adaptive-progress.md` — starting levels, the placement diagnostic, the per-path progress schema, and the adaptation rules.
- `references/visual-learning.md` — visual aids (diagrams, charts, interactive SVG or animations) and the verified **Watch & See** video section.

## 1. Onboarding (`/learn-setup`)

Run this when the user starts, or when no state file exists and the user asks for a lesson or quiz.

1. Read `~/.learn-the-world/state.json` if it exists. If it exists, summarize the current setup in 2–3 lines and ask what to change. If that state has no starting level for the path, ask the starting-level question before the next lesson.
2. **Mandatory: ask the starting level** for the chosen path or topics, before picking or generating Lesson 1. Ask it together with the setup questions, and before any lesson is delivered. Follow `references/adaptive-progress.md`. Offer:
   - **Beginner** — starting from scratch.
   - **Foundations** — knows some basics.
   - **Intermediate** — practicing, wants deeper models and edge cases.
   - **Advanced** — frontier or specialist depth.
   - **Not sure** — an optional 3-question placement diagnostic.
   Never assume a default level. If the user skips it, ask again before Lesson 1. If the user already named a level, record it.
3. Ask only for what is missing. Group the questions into one short message:
   - **(a) What to learn:** custom topics (English, math, physics, history, anything) **or** a path from `references/paths.md`: Electrician, Surgeon (Medical Foundations), Astronaut (Spaceflight Engineering), AI & Systems Engineering, Personal Finance & Economics, or Build Your Own Path.
   - **(b) Lesson cadence:** hourly, daily, every N days, weekly, or on demand. Ask for a preferred time of day when it matters.
   - **(c) Quiz cadence and size:** for example daily, every few days, or weekly, with 3, 5, or 10 questions (any number from 1 to 20).
   - **(d) Spaced-repetition mode:** default ladder `1d → 3d → 7d → 14d → 30d → 90d`, or a custom ladder.
   - **(e) Starting level:** the mandatory choice from step 2, if not answered yet.
4. If the user gives partial answers, fill the rest with defaults: daily lessons, quizzes on each due review, quiz size 5, default ladder. The starting level has no default.
5. For Build Your Own Path, generate a 3-tier syllabus with the template in `references/paths.md`, shaped by the starting level, and show the outline in one compact list for confirmation.
6. Write the state file using the schema in `references/spaced-repetition.md`, and create the per-path `progress` record from `references/adaptive-progress.md` with `current_level` and `starting_level`. Create `~/.learn-the-world/lessons/`.
7. **Grok Bot only:** offer to create scheduled routines for lesson delivery and for due reviews/quizzes, matching the chosen cadences. Create them when the user agrees. Each routine must stay silent when nothing is due, and must follow the 1-line link rule.
8. **Cursor IDE:** no routines. Tell the user to run `/learn-now` or `/learn-quiz` when they want a session, and mention due reviews in `/learn-status`.
9. Confirm in at most 3 lines: topics or path, starting level, cadences, quiz size, ladder, and whether routines were created.

## 2. Lesson delivery (`/learn-now` or a scheduled run)

1. Load the state. If it is missing, run onboarding first. If the state is version 1, migrate it as described in `references/adaptive-progress.md`.
2. Read the path's `progress` record. If `current_level` is missing or `null`, ask the mandatory starting-level question and wait for the answer. Do not deliver Lesson 1 before the level is known.
3. If the user says "too easy", "too hard", or names a level, recalibrate `current_level` immediately per `references/adaptive-progress.md`, then adapt this lesson.
4. Pick the lesson topic in this order:
   1. A topic the user names in the request.
   2. A pending remediation: if `pending_remediation` is not empty, deliver a short focused remediation or prerequisite recap on those `weak_concepts` before advancing.
   3. A due review (`next_review_at` is today or earlier), oldest first. If it has `weak_subtopics`, make it a targeted refresher on those subtopics.
   4. The next untaught syllabus item for `current_level`: Beginner and Foundations start in Tier 1, Intermediate starts in Tier 2, Advanced starts in Tier 3. When `adaptation` is `accelerate`, skip redundant basics the learner already knows, but never skip safety basics. Otherwise use the next custom topic in rotation.
5. Write the lesson with these sections:
   - **Why it matters** (2–3 sentences)
   - **Core concepts**
   - **Mental model** (an analogy or a simple picture in words)
   - **Worked examples** (at least one, step by step)
   - **Real-world application**
   - **Key takeaways** (3–5 bullets)
   - **Check yourself** (2–3 questions without answers shown; answers after the questions)
   - **Watch & See** (1–3 verified video or clip links, or omitted if none pass)
   - **Sources & Credibility** (mandatory, near the end)
   - **Brutal Fact-Check** (mandatory, the last section)
6. **Visual aids:** when a visual helps comprehension, include at least one in the lesson, next to the concept it explains: a clean kit `<Diagram>`, a chart, or a lightweight interactive SVG, stateful visual, or animation (for example toggling wind angle and force vectors, or stepping through a process). Give it a caption. Follow `references/visual-learning.md`.
7. **Watch & See:** add 1–3 verified, high-signal video or clip links (YouTube explainers, X/Twitter visual demos, animations, university lectures). For each, give a 1-line "why watch" note, the format, the duration when known, and a credibility score and tier. Never fabricate a URL. Omit the section if no link is verified and passes the quality bar. Follow `references/visual-learning.md`.
8. **Every lesson Page or lesson document must end with these two sections.** Follow `references/fact-check-rubric.md`:
   - **Sources & Credibility:** list every real source used, with a direct link that you verified. Never fabricate or guess a URL; if a link cannot be verified, name the source and write `link not verified`. Give each source a credibility score from 1 to 10 and a tier, plus a short reason: 9–10 (A) primary, peer-reviewed, official standard or code; 7–8 (B) university textbook or reference; 5–6 (C) reputable technical or journalistic source; 1–4 (D) blog, opinion, or unverified.
   - **Brutal Fact-Check:** audit the lesson's key claims without bias or fluff. Give each claim a verdict and its source. Explicitly flag common myths, simplified analogies that break down in practice, outdated rules or standards, and areas where experts genuinely disagree. Write `None found` for a clean area. End with a one-line bottom line.
   - These sections stay inside the lesson. Do not paste them into chat.
9. Keep one lesson readable in about 5–10 minutes. Match `current_level` for depth, vocabulary, and examples, using the level table in `references/adaptive-progress.md`. Match the user's language preference.
10. Deliver it without chat spam:
   - **Grok Bot:** create the lesson as a clean, well-structured **Page**. Then post **only one line** in chat: a short summary plus the link to open the lesson.
   - **Cursor IDE (no Page tool):** write the lesson to `~/.learn-the-world/lessons/<slug>.md`, or to `lessons/` in the workspace if the user asks. Then post **only one line** in chat: a short summary plus the file link.
   - If a Page cannot be created, fall back to the Markdown file and still post only the one line.
11. Record the lesson in the topic's `lessons` list (title, slug, link, date, kind `lesson` or `refresher`). Also append it to the path's `progress.completed_lessons` (kind `lesson`, `refresher`, or `remediation`, plus the level), update the path `streak`, and refresh `next_review_due`.
12. For a new topic, set `interval_index` to 0 and `next_review_at` to the lesson date plus the first ladder step (1 day by default). A refresher does not change the interval by itself; the next quiz does.
13. Scheduled runs: if nothing is due and the cadence does not call for a new lesson, send nothing.

Chat line format:

```text
📘 Lesson: Ohm's law — voltage, current, and resistance in one equation. Open: <lesson link>
```

Do not add the lesson text, a long outline, or follow-up walls of text under that line.

## 3. Custom-sized quizzes (`/learn-quiz`)

1. Load the state. If it is missing, run onboarding first. If the path has no `current_level`, ask the mandatory starting-level question first. Use the question count from the request if the user gives one; otherwise use `quiz_size` (default 5). Clamp to 1–20.
2. Choose topics: due reviews first, then recently taught topics. A user-named topic wins.
3. Match question difficulty to `current_level`. When `adaptation` is `accelerate`, add harder edge-case questions. When `weak_concepts` is not empty, include questions on those concepts. Mix question types:
   - **Active-recall multiple choice** (4 options, one correct, plausible distractors).
   - **Short applied scenarios** (a real situation where the user must apply the concept).
4. Present the quiz:
   - **Grok Bot, 1–5 questions:** use interactive multiple-choice question cards. Put scenario questions in the card as choices, or ask them right after the cards.
   - **Grok Bot, more than 5 questions:** create a quiz **Page** with the questions (answers in a separate section at the end) and post only one line with the link.
   - **Cursor IDE:** ask the questions cleanly in chat, one numbered list, or write `~/.learn-the-world/lessons/quiz-<slug>-<date>.md` and link it when the quiz is long.
5. Do not reveal answers before the user responds.
6. Grade each answer. For every miss, explain why in 1–2 concise lines.
7. Compute the score as a percentage and update spaced repetition per `references/spaced-repetition.md`:
   - **≥ 80%:** advance to the next interval.
   - **60–79%:** repeat the current interval.
   - **< 60%:** step back one interval and add the missed subtopics to `weak_subtopics` for a targeted refresher lesson.
8. Append the result to the topic's `history`, update the streak, and save the state.
9. Update the path's progress per `references/adaptive-progress.md`: append the score and date to `quiz_history`, update `mastered_concepts`, `weak_concepts`, `consecutive_high_scores`, the path `streak`, and `next_review_due`.
   - **Accelerate:** ≥ 85% on 2 consecutive quizzes → deepen upcoming lessons, skip redundant basics, add harder edge-case questions, and raise `current_level` by one (mention the level-up in one line).
   - **Reinforce:** < 70%, or the same concept missed twice → tighten the review to 1 day and queue a short remediation on `weak_concepts` before advancing.
   - **Manual:** if the user says "too easy", "too hard", or names a level, update `current_level` immediately.
10. Reply briefly: score, one line per miss, the next review date, and any level change or queued remediation. Offer a refresher link only when the score is below 60%.

## 4. Progress and mastery (`/learn-status`)

Read `~/.learn-the-world/state.json`, including each path's `progress` record. Show a compact summary, at most about 8 lines:

- Active path or topics, current tier, and `current_level`.
- Lessons completed (total, and this week), from `completed_lessons`.
- Reviews due today, and `next_review_due`.
- Recent quiz scores from `quiz_history`, and `consecutive_high_scores`.
- Mastered and weak concepts, plus any pending remediation.
- Adaptation mode (`accelerate`, `steady`, or `reinforce`), and the current and best streak.

If the user says "too easy", "too hard", or names a level, update `current_level` per `references/adaptive-progress.md` and confirm it in one line.

If the state file is missing, say so in one line and offer `/learn-setup`.

## Content safety

- Career paths are educational and conceptual. They are not professional certification, licensed trade instruction, or clinical training.
- For electrical work, medicine, and spaceflight, state safety limits inside the lesson Page when a topic involves real hazards. Do not give instructions that replace qualified supervision.
- Keep medical content at the level of concepts and reasoning. Do not give personal medical advice.

## State file rules

- Read the state before every change and write it back atomically (write a temp file, then rename).
- Every command (`/learn-setup`, `/learn-now`, `/learn-quiz`, `/learn-status`) reads the path's `progress` record, and every command that changes learning state writes it back.
- Never delete lesson history unless the user asks.
- Store dates as ISO 8601. Store `next_review_at` as a date in the user's local time zone.
