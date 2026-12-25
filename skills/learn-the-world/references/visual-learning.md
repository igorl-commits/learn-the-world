# Visual aids and Watch & See

Use these rules for every lesson Page (Grok Bot) or lesson file (Cursor), including refreshers and remediation lessons.

Visual aids and media stay inside the lesson. They never go into the chat. The chat still gets only the 1-line summary and the link.

## 1. Visual schemes, diagrams, and animations

Include at least one visual aid when it helps comprehension. Skip it only when a visual would add nothing, for example a pure vocabulary list.

Good choices:

- A clean kit `<Diagram>` for structures, flows, circuits, decision paths, and cause-and-effect chains.
- A chart for quantities, trends, or comparisons.
- A lightweight interactive SVG, stateful visual, or animation when the learner benefits from changing a variable or stepping through a process. Examples: toggling wind angle and seeing force vectors change; stepping through lock-out/tag-out; moving through the phases of a process.

Rules:

1. Put the visual next to the concept it explains, usually inside **Core concepts**, **Mental model**, or **Worked examples**.
2. Give every visual a one-line caption that says what to notice.
3. Keep it simple: few labels, clear arrows, no decoration.
4. An interactive visual must still make sense in its starting state, and must have a text explanation beside it.
5. Label units and directions. Do not draw values that contradict the lesson text.
6. In Cursor Markdown, where kit components and scripts may not render, use a Mermaid diagram, an inline SVG, or a clear text diagram instead.
7. Check the visual in the fact-check like any other claim: a wrong arrow or label is an error.

## 2. Watch & See (curated video and media)

Add a **Watch & See** section with 1–3 verified, high-signal video or clip links. Place it after **Check yourself** and before **Sources & Credibility**.

Good sources: YouTube explainers, X/Twitter visual demos, animations, and university lectures.

For each item give:

- Title and channel, publisher, or account.
- A direct link.
- Format, for example video, animation, lecture, or short clip.
- Duration, when known.
- A 1-line **why watch** note.
- A credibility score from 1 to 10 and its tier, using the rubric in `fact-check-rubric.md`.

Link rules:

- Open or confirm every link, and confirm that it shows the stated content.
- **Never fabricate, guess, or reconstruct a URL.**
- Judge quality by the content, the publisher's expertise, accuracy, and clarity. A popular video is not automatically high-signal.
- If no candidate passes the quality bar or can be verified, omit the **Watch & See** section. Do not fill it with weak links.
- If a video contains a myth, an outdated rule, or a simplification that breaks down, either leave it out or add a short caution in its note, and mention it in **Brutal Fact-Check**.

Format:

```markdown
## Watch & See

| # | Title | Link | Format | Duration | Why watch | Score | Tier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | <title, channel> | <verified direct link> | Video | 8 min | <one line> | 7/10 | B |
| 2 | <title, account> | <verified direct link> | Short clip | 0:45 | <one line> | 6/10 | C |
```

The lesson still ends with **Sources & Credibility** and then **Brutal Fact-Check**, in that order.
