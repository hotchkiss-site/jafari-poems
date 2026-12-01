---
type: log
scope: project
domain: websites
title: '2026-11-13 · desk — illuminated pages from graft; lachak corners; drafts on their own page'
status: active
inherits: ../CLAUDE.md
applies_to: []
last_verified: 2026-11-19
built_against: corpus-conventions@v3
supersedes: null
---

# 2026-11-13 · desk — illuminated pages from graft; lachak corners; drafts on their own page

*Ben, from a session in `jaanam/graft` (its entry `2026-11-13-8`): "ship that … ship tree eyes
too", "swap the lachak corners into jafari", "add links to the illuminated poems as a separate
subtle nav on the jafari home", "yes move drafts", and the poems' text at "18.8px on mobile,
22px desktop".*

## What changed

- **`illuminated/`**: *Moonlight, Sunlight*, *Nightingale couldn't weather a cloud* and *The
  tree in me (is) chafing green* as pages set with ornament, copied in by graft's
  `demo/poems/build.js` (`ship`), never edited here. Each has a five-ground switch, walnut by
  default; English at 22 px wide and 18.8 px on a phone; no line wraps. `illuminated/leaves.json`
  is the only thing the build reads from it: each poem's section gets an *Illuminated* pill, and
  a quiet line under the tabs names the three (ADR 0005).
- **Ornament**: `ornaments/corner-lachak.svg` (graft's lachak corner) replaced
  `corner-bhutan.svg` on the carpet; a run of `ornaments/band-faience-tulip.svg` opens the
  contents in place of the dogmoj dash, which stays in the preface; the colophon credits
  Racinet's plate.
- **Drafts**: `drafts.html`, under the same header (ADR 0006). `index.html` went from 721 to
  235 KB. An old `index.html#<draft-id>`, `#drafts` or `#toc-drafts` redirects there; a preface
  link to a draft follows it. CI builds and commits both pages and also runs on
  `illuminated/leaves.json`.
- `CLAUDE.md` describes both.

## Evidence

Commits `dd1bc31`, `cf9ed30`, `befc7fc`, `27b1ff9`, `27cfb76`; each Pages run succeeded and the
live pages were read back (`/drafts.html` 200; the nav line present; Crimson Text on
*Moonlight*). Locally, over HTTP: the three illuminated links answer 200; Preface and Poems tabs
work; `/#almond-flowers` on a full load lands on `drafts.html#almond-flowers`; layer badges
toggle on the drafts page; no sideways scroll at 390 px.

## Lessons

- A hash change on a loaded page runs no script: the draft redirect works on a full load and on
  an in-page click, not on a hand-edited hash.

**Tasks:** none closed; `pages-scope` stands (publishing only the book needs the Pages source
switched to Actions, Ben's setting). **Decisions:** ADR 0005, ADR 0006.
