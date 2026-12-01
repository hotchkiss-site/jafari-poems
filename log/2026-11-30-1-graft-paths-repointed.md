---
type: log
scope: project
domain: websites
title: '2026-11-30 · desk — graft and tazhib paths repointed'
status: active
inherits: ../CLAUDE.md
applies_to: []
last_verified: 2026-11-30
built_against: corpus-conventions@v3
supersedes: null
---

# 2026-11-30 · desk — graft and tazhib paths repointed

*From a brief by graft's consolidation (its leg 7, task `consumer-paths`).*

## What changed

- **`CLAUDE.md`**: `ornaments/` and `illuminated/` name graft at `C:\Oikos\corpus\graft`. The
  illuminated pages come from the scratchpad (`C:\Oikos\jaanam\poetry\written\illuminate`):
  graft's `demo/poems/build.js` sets its `demo/leaves.json` and copies the live leaves with
  `--ship`.
- **`build_collection.py`**: the `rule-dogmoj.svg` comment names graft's copy, not tazhib's.
- **ADR 0005**: a dated note at its foot with graft's path; nothing above it edited. No earlier
  ADR here carries such a note; the type is append-only. Its first commit is this one.
- Nothing vendored, rebuilt, pushed or deployed. No poem, layer or `draft` flag touched.

## Evidence

- The three files in `ornaments/` have the sha256 of graft's `persian/out/corner-lachak-mask.svg`,
  `persian/out/band-faience-tulip-colour.svg` and `ornaments/dist/rule-dogmoj.svg`.
- A build in a scratch folder gives `index.html` and `drafts.html` equal to the committed ones,
  line endings aside.
- Search outside `_to_delete/`, `log/` and `archive/`: `jaanam/graft` is left once, in ADR 0005's
  *Context*, true when written. No `jaanam\graft` or `jaanam/tazhib`. `tazhib-ground`, the
  ground switch's storage key, is in the three built pages in `illuminated/`, which change only
  by shipping again.
- `check-docs.mjs` passes, with `CLAUDE.md` and `docs/FORMATS.md` flagged stale against
  `build_collection.py`, as the dates already had them.

## Lessons

- The scratchpad takes pieces through graft's `lib/interface.js`; the builder that ships
  (`demo/poems/build.js`) does not require it and reads the files its leaves name.

**Tasks:** none closed. **Decisions:** none.
