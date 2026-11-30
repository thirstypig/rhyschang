# Architecture decisions

One line per decision, newest at the bottom. Read this before changing
architecture, and add a line for each new decision. The full reasoning for the
original choices is in `docs/superpowers/specs/2026-07-31-rhyschang-site-design.md`.

- 2026-07-31: Plain HTML/CSS with no build step, chosen over Astro, because a toolchain adds three failure points before a beginner sees a first change. Cost: no components, so shared markup is duplicated; revisit past about five pages.
- 2026-07-31: GitHub Pages deploying from the `main` branch, no Actions workflow; `CNAME` holds the bare apex domain, `.nojekyll` is present.
- 2026-07-31: No test framework; a verification checklist in the design spec instead.
- 2026-09-12: `MASTER-PORTS.md` removed from git and gitignored, because it had been publicly reachable; local preview moved to registry port 3150.
- 2026-11-30: Vibe Coding Playbook adopted. Its "each feature in its own folder" rule is adapted for a folder-routed static site: pages stay at `name/index.html`, and shared code stays in the root `style.css` and `theme.js`. No page file is ever moved to satisfy a module rule.
- 2026-11-30: The playbook's Playwright rule is met with a manual Playwright MCP pass, not an installed framework, to keep the no-Node decision above.
- 2026-11-30: `.env` added to `.gitignore` as a guard. The site has no secrets today.
