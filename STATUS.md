# STATUS — rhyschang

**Last updated:** 2026-12-23

## One-line description
Personal site for Rhys Chang whose first page is a kid-friendly guide to building and publishing the site with Claude Code or Codex.

## Scope / positioning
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
- https://rhyschang.com
- https://rhyschang.com/howto/

## Shipped (last 60 days)
- 2026-12-23: Google Analytics 4 (G-VW4XWV85EF) on both pages, with a one-line note at the bottom of each page saying the site uses it. Google signals is on.
- No feature work. The last commit was 2026-09-12.
- Housekeeping on 2026-09-12: MASTER-PORTS.md removed from git (it had been publicly reachable); local preview port moved from 8000 to 3150.

## In progress
- None recorded.

## Open bugs / known issues
- The collaborator invite has not been sent or accepted (spec checklist).
- Three optional AAAA records are not yet added (affects IPv6-only visitors only).
- README's layout section still calls the home page a "placeholder", and README and the spec still say no port is claimed, despite the 3150 change.

## Next phases (in order)
1. Replace the generic home-page copy with real content about Rhys.
2. Replace the sixteen guessed idea stickers with his actual interests.
3. Make the prompt bank in the guide specific to him.
4. Per the spec, revisit "no components" past roughly five pages.

## Decisions changed recently
- 2026-12-23: The site now counts visits with Google Analytics 4. Why: Uncle Jimmy wanted analytics across all the family sites. Every page says so in a note at the bottom.
- Local preview port: 8000 → 3150, to match the sibling sites (2026-09-12).
- MASTER-PORTS.md: committed → gitignored, because the repo is public (2026-09-12).
