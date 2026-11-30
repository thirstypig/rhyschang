# Setup plan (Vibe Coding Playbook, 2026-11-30)

Plans only. Nothing here has been executed. Each item needs the owner's go-ahead.

## 1. Testing plan

**Today:** no tests, no runner, no CI, by an explicit decision in the design
spec ("No test framework — disproportionate here. Checklist instead."). The
checklist there is the current test suite.

**Tools:** keep the repo free of Node. Two options, the owner's call:

- **A (recommended for now):** no installed tooling. Claude Code runs a manual
  Playwright MCP pass against the spec's checklist before each push.
- **B (later):** `@playwright/test` in a separate `tests/` folder with its own
  `package.json`, run only by a GitHub Actions workflow, so Rhys's edit-and-push
  loop never needs `npm install`. This adds the repo's first workflow.

**First flows to cover** (they mirror the spec's checklist):

1. `/` and `/howto/` load at the custom domain with no console errors or
   missing assets, and `/howto` redirects to `/howto/`.
2. The day/night toggle switches, persists across a reload, and shows no flash
   of the wrong theme on load.
3. The two-column guide blocks stack below 44rem (test at a phone width).
4. The family cards share one row at equal height on desktop.
5. Every outbound link returns a page, not a 404.

## 2. Module isolation plan

**Constraint:** GitHub Pages serves `name/index.html` at `/name`. Page files
never move.

**Mapping today:** each page is its own feature (`index.html`,
`howto/index.html`). Shared code is already isolated in `style.css` and
`theme.js`. The small inline anti-flash theme snippet in each page's `<head>`
is intentionally inline; moving it into a file would reintroduce the flash.

**Order, lowest risk first:**

1. Nothing now. The spec says to revisit "no components" past about five pages.
2. At that point, the lowest-risk step is a per-page folder convention for any
   page-specific CSS (`name/page.css`) rather than growing `style.css`.
3. Duplicated header and footer markup is the real cost at scale. Fixing it
   needs a build step or client-side includes, which reopens the no-Node
   decision. What could break: the beginner workflow itself.

## 3. Logging plan

This is a static site with no server and no build, so there is nothing to log
on the server side, and none should be invented.

- **Deploys:** GitHub Pages' deployment history is the only log.
- **Client errors:** not added. An error reporter or analytics is a third party
  receiving a child's site visitors' data, and needs the owner's decision.
  Recommendation: do not add one.
