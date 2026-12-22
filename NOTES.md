# Notes - Front Door
Updated 2026-12-22. Single owner of current state.

## 1. Where we are
- Old standalone repo for notes.varunagarwal.com. The content moved to the blog repo (`blog/notes/`) and has been live there since 2026-12-15; make changes there.
- Remote `origin` (github.com/Dr-VarunAgarwal/notes), branch `main`.
- Next (from about 29 Dec): redirect this subdomain to blog.varunagarwal.com/notes/, then archive this repo.

## 2. Left half-done
- Redirect and archive (see ../blog/docs/REORG_CUTOVER.md).

## 3. How to work
- Plain static HTML, no build step.
- Deploy: push `main` (GitHub Pages; `CNAME` sets the domain).
- New content goes to `blog/notes/`, not here.

## 4. Links
- [ROADMAP.md](ROADMAP.md)
- [CLAUDE.md](CLAUDE.md)
- [../blog/BLOG.md](../blog/BLOG.md)
