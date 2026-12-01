# 6. Drafts are their own page

- **Status:** Accepted
- **Date:** 2026-11-13
- **Scope:** `build_collection.py`, `index.html`, `drafts.html`, `.github/workflows/build.yml`
- **Supersedes:** the Drafts tab inside `index.html`

## Context

The 144 drafts made up 471 of `index.html`'s 721 KB, though a reader of the book never needs
them. Ben: "yes move drafts".

## Decision

`index.html` keeps the book (Preface and Poems). The drafts are `drafts.html`, under the same
header, its Drafts tab a link. An old link to a draft (`#<draft-id>`, `#drafts`, `#toc-drafts`)
is sent there. CI builds and commits both pages.

## Consequences

The book page is 235 KB. Publishing only the book (not the repo root) is still open
(`pages-scope`).
