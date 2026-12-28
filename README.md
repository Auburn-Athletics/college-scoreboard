# College Scoreboard

Out-of-town college scoreboard for videoboard shows (football, men's and women's basketball, baseball), with live ESPN scores.

- Dashboard: open the site root.
- Output links for DAK / remote computers: `https://jrm0052.github.io/college-scoreboard/?<board code>/<output number>` (use **Copy link** in the dashboard).
  - Football screens use outputs 1-5 (`.../1`, `.../2`, ...). Basketball screens have their own links starting at 20 (`.../20`, `.../21`, ...).
  - The venue picked on the dashboard (Football / Basketball tab) follows the dashboard live. The other venue's screens keep running on their own with live ESPN scores and that venue's last saved rundown and layouts.
  - Data feeds and Stream Deck commands still use the output's position (1-5) in the venue that is on the dashboard.

## New dashboard design (preview)

`preview.html` is the redesigned dashboard. Open it at `.../college-scoreboard/preview.html`. It keeps its own settings and its own board code, so it never changes the live dashboard or its screens. The first time it opens in a browser it starts from a copy of the live dashboard's setup. The boards themselves look exactly the same.

To make it the live dashboard: replace `index.html` with `preview.html` (same file, renamed). At that address it uses the live settings, board code and links again.

The design rules (spacing, type, grid, sizes, contrast) are in `DESIGN.md`, and `tests/test36.js` enforces them.

## Checks

`tests/` holds automated checks that open the app in a headless browser with saved ESPN responses (`tests/fixtures/`) and confirm the dashboard, outputs, venue screens, rotation, players, fantasy and standings all behave. GitHub runs them on every change (Actions tab → "Scoreboard checks"). To run them on a computer: `npm install playwright && npx playwright install chromium && node tests/run-all.js`. For the new design: `node tests/run-all.js preview`.
