# drussellmrichie.github.io

Russell's personal site: a single hand-written `index.html` (inline CSS, no build step),
served by GitHub Pages from `master`. A push is live within a minute or two; check
`gh api repos/drussellmrichie/drussellmrichie.github.io/pages/builds/latest`.

## Working on it

- **Show a local draft before pushing.** Preview with the `site` entry in
  `.claude/launch.json` (a Python `http.server` on port 8765; `.claude/` is gitignored), and
  check phone width and dark mode. Russell approves the draft, then it goes live.
- **Keep content evergreen.** Russell does not want to update the page often. No dates or
  statuses in prose ("now", "under review", "accepted at"), no project-specific cards that
  will finish. Current work describes standing areas of focus. Lists that grow link out to a
  source that updates itself (Google Scholar, the Progress & Poverty Substack, GitHub).
- **Contact details mirror his PPI email signature**: PPI address as primary, Gmail as
  personal, and the cal.com "coffee" and "video-chat" scheduler links. If the signature
  changes, change the site to match.
- Papers without a public version are listed as "Working paper" with no link. Link a
  preprint once one is posted, never the private paper repos.
- Keep `files/richie_vita.pdf` at that exact name so a CV update touches no HTML. Files in
  `files/` and `images/` that the page no longer links may be linked from elsewhere; leave them.
- `cats.html` and `whistle-to-notes.html` are separate standalone pages.
