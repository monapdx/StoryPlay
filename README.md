# 𝐒𝐓𝐎𝐑𝐘𝐏𝐋𝐀𝐘

<img src="https://raw.githubusercontent.com/monapdx/StoryPlay/refs/heads/main/screenshots/storyplay-banner.png"> 

**Build interactive experiences visually.**

**[StoryPlay](https://monapdx.github.io/StoryPlay/)** is a visual editor for building interactive experiences.

Create **branching stories**, chat fiction, RPG dialogue, escape rooms, personality quizzes, interactive tutorials, decision trees, and **narrative games** using an intuitive node-based editor.

Design visually, preview instantly, organize characters and variables, validate your project with **built-in diagnostics**, and **export your work** as structured JSON.

## 𝐒𝐂𝐑𝐄𝐄𝐍𝐒𝐇𝐎𝐓

<img src="https://raw.githubusercontent.com/monapdx/StoryPlay/refs/heads/main/screenshots/new-story.png">

## 𝐂𝐎𝐍𝐓𝐄𝐍𝐓𝐒

- [StoryPlay](#storyplay)
  - [Block types](#block-types)
  - [Characters and reference tokens](#characters-and-reference-tokens)
  - [Built-in demo stories](#built-in-demo-stories)
  - [Features](#features)
  - [Export](#export)
  - [Tech stack](#tech-stack)
  - [Running locally](#running-locally)
  - [Changelog](#changelog)
  - [Planned features](#planned-features)

## 𝐁𝐋𝐎𝐂𝐊 𝐓𝐘𝐏𝐄𝐒

### 𝐒𝐓𝐎𝐑𝐘 𝐁𝐋𝐎𝐂𝐊𝐒

- **Narrative** — Body text plus branching **choices** (label, target node, optional **conditions** and **effects** on variables).
- **Chat** — The block content is the **opening message** the player receives (`Name: message`). Choices on a chat block are **chat replies** (not normal go-to choices): each has a reply button, optional player bubble text, and a unique **NPC response**. The NPC speaker is taken from the opening message when you omit a `Name:` prefix. Set **Exit to block after this reply** when that turn should leave the chat and continue the story.
- **Timed** — **Countdown**; at zero the preview can jump to a **timeout target** node and apply **timeout effects** (same effect model as choices).
- **Ending** — Typically has no choices; used as a terminal beat.

### 𝐌𝐈𝐍𝐈-𝐆𝐀𝐌𝐄 𝐁𝐋𝐎𝐂𝐊𝐒

Edited in the sidebar summary plus a **full-screen mini-game editor** (header: **Open Mini-Game Editor** when a mini-game node is selected):

- **Trait picker** — Pick traits within min/max counts; optional **trait list variable** and per-trait variable patches.
- **Persuasion** — Score, threshold, turns, dialogue lines with deltas; **success** / **failure** branch node ids and optional score/success variables.
- **Choice weighting** — Distribute a fixed **point budget** across options; optional **result variable**, **variable prefix**, and exact-total lock.

## 𝐂𝐇𝐀𝐑𝐀𝐂𝐓𝐄𝐑𝐒 & 𝐑𝐄𝐅𝐄𝐑𝐄𝐍𝐂𝐄 𝐓𝐎𝐊𝐄𝐍𝐒

Define characters once in the full-screen **Characters** workspace (`{ id, name, description, aliases }`).

Insert **`{{character:char_id.name}}`** tokens into block content, choice labels, and chat lines. Renaming a character updates every reference at play time. Tokens tolerate optional whitespace (e.g. `{{character: char_id.name}}`).

Use **Insert character** in text fields for a dropdown that inserts tokens at the cursor and shows a live preview when tokens are present.

## 𝐃𝐄𝐌𝐎 𝐒𝐓𝐎𝐑𝐈𝐄𝐒

New projects start **blank** (empty canvas). Load a starter from **Example stories** in the header (with confirmation if you already have content):

- `Crossroads` (simple branch)
- `Market Day` (variables + conditional buy + chat)
- `Timed Nerve` (countdown + timeout result)
- `Escape Room` (chat + timed + key logic)
- `Guild Audition` (trait picker → persuasion → choice weighting → gated endings)

## 𝐅𝐄𝐀𝐓𝐔𝐑𝐄𝐒

- **Graph canvas** (React Flow): add nodes, drag positions, draw connections from handles to create choices, **search**, **minimap**, **controls**, background grid.
- **Block inspector**: title, `blockType`, collapsible content (narrative / chat / ending / mini-game prompt), timed timer + timeout wiring.
- **Choice editor**: collapsible choice rows (click the row or the blue **▾** arrow to expand). Targets, conditions (`equals`, `notEquals`, numeric compares, …), effects (`set`, `add`, `subtract`, `toggle`). Chat blocks add **chat reply** vs **go to block** choice types.
- **Characters workspace** and **Variables workspace** (full-screen editors for story-wide data).
- **Story diagnostics** (graph health: missing targets, undefined variables in conditions/effects, missing chat NPC responses, etc.).
- **Guided tour** — Nine-step onboarding on first visit (canvas, add block, sidebar, add choices, expand choices, preview, variables, export, templates). The tour seeds example choices and highlights the expand arrow. Replay anytime via **Tutorial** in the header.
- **Play Preview** (sidebar **Quick preview**): start from selected node, follow allowed choices, **Back** (history), **Reset**; supports narrative, chat (staggered reveal, player/NPC reply turns, character token resolution), timed auto-advance, and the three mini-game UIs.
- **Play in new tab**: opens `#/play` player mode and keeps that tab in sync with debounced editor snapshot updates after first launch (includes `characters` for token resolution).
- **Export Game** (header): downloads **StoryPlay export v1** JSON (`schemas/storyplay-export.v1.schema.json`). In **dev** only: `window.__storyplayLogExport()` and `window.__storyplayDownloadExport()` in the console.
- **Import Project** (header): validate and replace the current project from a StoryPlay JSON file.
- **Documentation** (`#/docs`): wiki-style in-app guides (white reading layout)—getting started, block types, variables, import/export, JSON format, shortcuts, and more.

## 𝐄𝐗𝐏𝐎𝐑𝐓

The file includes `formatVersion`, optional `exportedAt`, and `story: { variables, variableMeta?, characters?, nodes }` (same shape as editor state). Variables may hold JSON primitives, arrays, or objects used by mini-game results. Imports are checked against the canonical v1 JSON Schema and then receive separate graph-integrity validation. TypeScript wire types are generated with `npm run schema:types`. **Edges** are not stored; they are implied by node destinations such as `choices[].targetNodeId`, `continueNodeId`, and timeout/success/failure targets.

## 𝐓𝐄𝐂𝐇 𝐒𝐓𝐀𝐂𝐊

React · Vite · React Flow · JavaScript · TypeScript (mini-game block views and `src/types`)

<img src="https://raw.githubusercontent.com/monapdx/StoryPlay/refs/heads/main/diagram.png">

## 𝐑𝐔𝐍𝐍𝐈𝐍𝐆 𝐋𝐎𝐂𝐀𝐋𝐋𝐘

```bash
npm install
npm run dev
npm run build
```

Then open [http://localhost:5173](http://localhost:5173).

**Documentation:** [http://localhost:5173/#/docs](http://localhost:5173/#/docs) (wiki-style guides; or click **Documentation** in the editor header).

**Itch.io build:** [https://monapdx.itch.io/storyplay](https://monapdx.itch.io/storyplay) — click **Run tool** on the project page.


## 𝐂𝐇𝐀𝐍𝐆𝐄𝐋𝐎𝐆

See [CHANGELOG.md](CHANGELOG.md) for release notes and notable changes.

## 𝐏𝐋𝐀𝐍𝐍𝐄𝐃 𝐅𝐄𝐀𝐓𝐔𝐑𝐄𝐒

- **Import** v1 JSON into the editor (with validation and clear errors).
- **Runtime** application of **enter effects** on node entry (data exists today; Play Preview does not run them).
- **Richer distribution**: asset bundling, optional runtime-only export, ZIP or single-file player.
- **Additional mini-games** (see “Planned mini-games” badges above).
- **Puzzle widgets** and deeper **inventory** flows.
