# CLAUDE.md

Guidance for Claude Code when working in this repository.

---

## Overview

Pet Stoyanova's personal portfolio site: a single static page presenting design projects, skills and contact links.

- **Repository**: `Petantse/petantse.github.io` on GitHub (public)
- **Live site**: https://petantse.github.io/ (GitHub Pages, deployed from `main`)
- **Predecessor**: `Petantse/petya_stoyanova` holds the history up to 2026-12. This repo started fresh from its `master`.
- **Last substantial work**: 2017. Expect dated patterns (jQuery, hand-compiled Sass) and treat them as the starting point, not as conventions to preserve.

---

## Structure

| Path | What it is |
|------|------------|
| `index.html` | The whole site: welcome banner, header, project tabs, skills pane |
| `css/main.scss` | Source styles: variables, mixins, all components |
| `css/main.css` + `main.css.map` | Compiled output of `main.scss`. Never edit by hand |
| `css/normalize.css` | Third-party reset |
| `js/main.js` | jQuery behaviour: welcome dismiss, project tab switching, skills pane |
| `pix/` | Project images, logo (SVG) |
| `fonts/` | Socialico icon font + its licence |

### External dependencies (loaded from CDNs in `index.html`)
- jQuery 3.1.1
- Font Awesome (kit script)
- Google Fonts: Source Sans Pro

---

## Styles

- Brand colours, type scale and grid live as Sass variables and mixins at the top of `css/main.scss`. Use them; never hard-code a colour or size that already has a variable.
- After changing `main.scss`, recompile so `main.css` and `main.css.map` stay in sync. Sass isn't installed on this machine, so if a compile is needed, say so and suggest installing it (e.g. `npm install -g sass`, then `sass css/main.scss css/main.css`) rather than editing the compiled CSS.

---

## Branches and deployment

| Branch | Role |
|--------|------|
| `main` | Default branch and what GitHub Pages serves (Settings → Pages → Deploy from a branch → `main`, `/`) |

**Publishing**: anything pushed to `main` goes live within a few minutes. Do work on a feature branch and confirm with Pet before merging or pushing to `main`, since that changes the public site.

---

## Working here

- Run the site locally by opening `index.html`, or serve the folder (e.g. `python3 -m http.server`) and visit `http://localhost:8000`.
- Check changes at both phone and desktop widths: this is a public, end-user-facing page.
- Commit as Pet's personal GitHub account (Petantse). Never use a work identity in this repo.
- Commit messages follow `<type>: <description>` (feat, fix, refactor, docs, chore, style).

---

## Memex

Specs for this repo live in the `pet/personal` Memex.

- Pass `memex=pet/personal` to every scoped Memex tool. Never use another Memex for this repo.
- Orient with `list_docs` / `get_doc` before changing anything.
- Resolve decisions before creating tasks; tasks exist only in the `build` phase.
- Reference items by handle: spec-N, dec-N, t-N, ac-N.
