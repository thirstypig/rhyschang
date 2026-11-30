# STATUS — rhyschang
Last updated: 2026-11-30
TL;DR: Rhys's site is live with its kid-friendly how-to guide, and the playbook docs pull request is waiting for your review. Next is replacing the generic home page and idea stickers with real things about Rhys.

## What it is
Personal site for Rhys Chang whose first page is a kid-friendly guide to building and publishing the site with Claude Code or Codex.
- The guide (`/howto`) is the product; the rest of the site comes later.
- Audience: a total beginner, pitched at roughly a five-year-old. Four steps are marked "grown-up helps".
- Home page: name, idea stickers, links to family sites, and a promise to hand over the domain and hosting.
- Meant to be maintained by a beginner, so there is no build tooling.

## Stack & hosting
- Plain HTML/CSS plus a small `theme.js` for a manual day/night toggle. No Node, bundler or tests; verified against a checklist instead.
- GitHub Pages, deployed from the `main` branch (no Actions workflow). `CNAME` holds the apex domain; `.nojekyll` is present.
- DNS registered at Squarespace and pointed at GitHub Pages.
- Local preview: `python3 -m http.server 3150`.

## URLs
- Live: https://rhyschang.com
- Guide: https://rhyschang.com/howto/
- Repo: https://github.com/thirstypig/rhyschang

## Shipped recently
- 2026-11-11: STATUS.md added for Claude chat sync.
- 2026-09-12: Local preview port moved from 8000 to 3150 (PR #2).
- 2026-09-12: MASTER-PORTS.md removed from git (it had been publicly reachable); PORTS.md retired (PR #1).
- 2026-08-07: Docs fix: the port registry named a host that had 404'd since 2026-08-05.
- 2026-07-31: Long commands in the guide wrap instead of scrolling off screen.
- 2026-07-31: Family cards evened up and fit on one row; note that Tobin and Jarren are brothers.
- 2026-07-31: Handover promise added to both pages; Uncle Jimmy link; links to cousins' sites; favicon.
- 2026-07-31: Whimsical kid-facing redesign with a day/night switch.

## In progress
- PR #3 (setup/playbook): adds the Vibe Coding Playbook rules to CLAUDE.md, plus `docs/decisions.md`, a spec template and `docs/setup-plan.md`, and adds `.env` to `.gitignore` as a guard (the site uses no secrets). Adapted for a no-build site: pages stay at `name/index.html`, shared code stays in `style.css` and `theme.js`, and browser checks are a manual Playwright pass against the design spec's checklist. Docs only; awaiting Jimmy's review.

## Open issues / blockers
- The collaborator invite has not been sent or accepted (spec checklist).
- Three optional AAAA records are not yet added (affects IPv6-only visitors only).
- README's layout section still calls the home page a "placeholder", and README and the spec still say no port is claimed, despite the 3150 change.

## Next up
1. Review and merge PR #3.
2. Replace the generic home-page copy with real content about Rhys.
3. Replace the sixteen guessed idea stickers with his actual interests.
4. Make the prompt bank in the guide specific to him.
5. Per the spec, revisit "no components" past roughly five pages.

## Recent decisions
- 2026-11-30: Browser checks stay a manual Playwright pass, not a test framework. Why: the spec rules out a test framework and the README rules out Node.
- 2026-09-12: Local preview port 8000 to 3150. Why: to match the sibling sites.
- 2026-09-12: MASTER-PORTS.md committed to gitignored. Why: the repo is public.

## Needs Jimmy
- Review and merge PR #3. Before merging, note that GitHub Pages serves this repo's Markdown files publicly (as it already does README.md, CLAUDE.md and STATUS.md); they contain nothing private.
- Send the collaborator invite (spec checklist).
- Optionally add the three AAAA records at Squarespace.
