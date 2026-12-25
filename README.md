# Learn the World

**Your personal virtual academy in Grok Bot & Cursor.**

Pick any topics — English, math, physics, history, anything — or follow a curated career path such as **Electrician**, **Surgeon**, or **Astronaut**. The academy sends micro-lessons on your schedule, quizzes you with as many questions as you like, and brings each topic back on spaced-repetition intervals so it sticks.

## Zero-spam chat

Lessons never flood the chat. Each lesson is a clean **Page** in Grok Bot (or a Markdown file in Cursor). The chat gets one line and a link to open it.

**In chat you see only this:**

> 📘 Lesson: Ohm's law — voltage, current, and resistance in one equation. Open: <lesson link>

The link opens the full lesson with core concepts, a mental model, worked examples, real-world application, and key takeaways.

## Sources, credibility, and brutal fact-check

Every lesson Page or lesson document ends with two mandatory sections:

- **Sources & Credibility:** direct links to every real source used (never fabricated URLs), each with a credibility score from 1 to 10 and a short reason.
  - **9–10:** primary, peer-reviewed, official standard or code.
  - **7–8:** university textbook or reference.
  - **5–6:** reputable technical or journalistic source.
  - **1–4:** blog, opinion, or unverified.
- **Brutal Fact-Check:** an unbiased, no-fluff audit of the lesson's key claims. It flags common myths, simplified analogies that break down in practice, outdated rules or standards, and areas where experts genuinely disagree.

Details: `skills/learn-the-world/references/fact-check-rubric.md`.

## Spaced-repetition reviews

Default review ladder:

```text
1 day → 3 days → 7 days → 14 days → 30 days → 90 days
```

- Score **80% or more**: move to the next interval.
- Score **60–79%**: repeat the current interval.
- Score **below 60%**: step back one interval and get a targeted refresher on weak subtopics.

The ladder is customizable.

## Curated career paths

Each path has three tiers: Foundations → Intermediate → Applied Mastery.

| Path | Examples of what you learn |
| --- | --- |
| Electrician | Safety and lock-out/tag-out, Ohm's and Kirchhoff's laws, three-phase power, wiring and codes, grounding and GFCI, troubleshooting, solar and EV |
| Surgeon (Medical Foundations) | Anatomy and physiology, sterile field, shock, instruments and suturing concepts, perioperative care, trauma triage, imaging basics |
| Astronaut (Spaceflight Engineering) | Orbital mechanics and delta-v, propulsion, life support, microgravity physiology, EVA and spacesuits, guidance and control, mission operations |
| AI & Systems Engineering | Linear algebra and probability, transformers, distributed systems, inference optimization, evals, security and alignment |
| Personal Finance & Economics | Compounding, inflation, tax-advantaged investing, asset allocation, financial statements, behavioral finance |
| Build Your Own Path | A generated 3-tier syllabus for any domain |

Paths are educational and conceptual. They are not professional certification or clinical training.

## Commands

| Command | What it does |
| --- | --- |
| `/learn-setup` | Choose topics or a path, lesson cadence, quiz cadence and size, and the review ladder. |
| `/learn-now` | Get the next lesson as a linked Page or file. |
| `/learn-quiz` | Take a quiz with your chosen number of questions. |
| `/learn-status` | See progress, due reviews, the next review, and streaks. |

## What's included

- `skills/learn-the-world/SKILL.md` — onboarding, lesson delivery, quizzes, and progress workflows.
- `skills/learn-the-world/references/paths.md` — curated syllabi and the custom-path template.
- `skills/learn-the-world/references/spaced-repetition.md` — review ladder, scoring rules, and the state schema.
- `skills/learn-the-world/references/fact-check-rubric.md` — sources and credibility rubric, and the brutal fact-check format.
- `commands/learn-setup.md`, `commands/learn-now.md`, `commands/learn-quiz.md`, `commands/learn-status.md` — quick commands.

Progress is stored locally in `~/.learn-the-world/state.json`. Lesson files go to `~/.learn-the-world/lessons/`.

In Grok Bot, setup can create scheduled routines for lessons and due reviews. In Cursor, run the commands when you want a session.

## Installation

### Cursor Marketplace

Search for **learn-the-world** in the Marketplace and install it. (Listing depends on marketplace review.)

### From GitHub

Add or import the repository `https://github.com/igorl-commits/learn-the-world` as a plugin, or clone it into your local plugins folder:

```bash
git clone https://github.com/igorl-commits/learn-the-world.git ~/.cursor/plugins/local/learn-the-world
```

### Local folder

Copy the plugin files into:

```text
~/.cursor/plugins/local/learn-the-world/
```

Then reload the app and enable the plugin under **Customize**.

## License

Licensed under **MITNC-1.0** (MIT + No Claude). See [LICENSE](LICENSE). License text source: https://github.com/the-shop/mitnc.
