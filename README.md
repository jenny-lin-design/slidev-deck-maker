# slidev-deck-maker

A Claude Code plugin that lets you build presentations **entirely through conversation**:

- **[Slidev](https://sli.dev)** — write slide decks in Markdown with Vue components, code highlighting, diagrams, and export to PDF/PPTX.
- **[Anime.js v4](https://animejs.com)** — inject fine-grained motion: timelines, staggered reveals, SVG morphing, spring/elastic easing.

Bundles two skills that Claude auto-triggers when you talk about presentations or animation.

## What's inside

```
plugins/slidev-deck-maker/
└─ skills/
   ├─ slidev/    # official Slidev skill (SKILL.md + 52 reference docs)
   └─ animejs/   # Anime.js v4 skill (SKILL.md + api-reference + examples)
```

Skills sourced from:
- https://github.com/slidevjs/slidev/tree/main/skills/slidev
- https://github.com/BowTiedSwan/animejs-skills

## Install

In Claude Code (CLI, Desktop, or **Cowork** — same commands everywhere):

```
/plugin marketplace add <your-github-user>/slidev-deck-maker
/plugin install slidev-deck-maker@jenny-skills
```

Then reload: `/reload-plugins`

## Use

Just describe what you want, e.g.:

> 幫我用 Slidev 做一份關於 Q3 產品路線圖的簡報，首頁標題用 anime.js 淡入，重點條列逐項出現。

The `slidev` and `animejs` skills trigger automatically.

## Requirements

- Node.js 18+ (for running Slidev locally: `npm run dev`)
- For PDF/PPTX export: `npm add -D playwright-chromium`
