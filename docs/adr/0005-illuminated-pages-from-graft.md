# 5. Illuminated pages are copied in from graft; the book links them quietly

- **Status:** Accepted
- **Date:** 2026-11-13
- **Scope:** `illuminated/`, `ornaments/`, `build_collection.py`
- **Supersedes:** nothing

## Context

`jaanam/graft` sets single poems with ornament grown for them. Ben chose poems ready to go
live ("ship that … ship tree eyes too"), the lachak corner for the carpet ("swap the lachak
corners into jafari"), and links to them "as a separate subtle nav on the jafari home". The
house rule holds: production never depends on an experiment.

## Decision

- An illuminated poem is a page in `illuminated/`, copied in as built by graft's `ship`; it is
  never edited here, and is replaced by shipping again.
- The build reads only `illuminated/leaves.json` (poem, page, title): each poem's section links
  its page, and one muted line under the tabs names them all.
- Ornament on the book is vendored by copy into `ornaments/`; the lachak corner replaces
  `corner-bhutan`, and the faience tulip band opens the contents.
- An illuminated poem's English is set at 22 px on a wide screen and 18.8 px on a phone, and
  no line is wrapped (Ben, 2026-11-13; graft's DECISIONS).

## Consequences

Changing an illuminated page is graft's work, then a commit here. The words on the pill and
the nav line are the agent's until Ben gives his (graft `illuminated-words`).

*Note, 2026-11-30:* graft moved to `C:\Oikos\corpus\graft` (2026-11-29).
