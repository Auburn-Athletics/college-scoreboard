# Dashboard design spec

Applies to every page of the dashboard (Control, Settings, Integrations, Backup, Users, sign-in, menus and panels).
It does **not** apply to the venue graphics: those follow each client's branding.

Order of authority: **Apple HIG** first, usability and accessibility before looks. The other systems fill in what Apple leaves open for the web.
`tests/test36.js` enforces this file: 19 screens at 7 window sizes (`node tests/run-all.js preview`).

## Spacing: one scale

| Token | px | Use |
|---|---|---|
| `--s1` | 4 | Inside a group: icon buttons, label to field |
| `--s2` | 8 | Between related controls, button to button |
| `--s3` | 12 | Padding in buttons and fields; between rows of controls |
| `--s4` | 16 | Between groups, small cards, page edge |
| `--s6` | 24 | Page card padding; page edge and gutters from 1600 up |
| `--s8` | 32 | Reserved for the arrow inside a select; large breaks |
| `--s12` | 48 | End of a page |

- 4px base (Fluent 2). Every step also exists in Atlassian's and Carbon's scales, so nothing is mixed.
- Left out on purpose: 2, 6, 10, 14, 18, 20. If a gap needs one of those, the layout is wrong.
- Rule: space inside a group is always smaller than space around it.

## Type: four sizes, all from Apple's macOS table

| Token | Size / line | Apple style | Use |
|---|---|---|---|
| `--t-xl` | 22 / 28 | Title 1 | Page title, product name |
| `--t-l` | 17 / 24 | Title 2 | Pane and card titles |
| `--t-m` | 15 / 20 | Title 3 | Names, scores, buttons, fields |
| `--t-s` | 13 / 20 | Body | Labels, hints, times |

- Line heights are rounded to the 4px grid. Sizes are in rem, so the browser's text size setting works.
- Phones use Apple's iOS sizes: 28, 20, 17, 15. The tab bar label is 12.
- One interface typeface (Archivo). The scoreboard face is only for the product name. Weights 400 to 700, never light.

## Grid and layout

- **Control page:** fixed side panes and a fluid middle (Carbon). Pane widths are multiples of 8.
- **Settings pages:** 24 columns (Ant Design), cards span 12 or 24, up to 1296px wide (Atlassian fixed-wide).
- **Gutters:** 16, then 24 from 1600 up, Ant's (16 + 8n).
- The top bar, panes and page titles share one left edge (`--margin`).

| Window | Layout | Edge |
|---|---|---|
| 1920+ | Games, rundown, outputs, settings | 24 |
| 1600 to 1919 | Three panes; settings take the games pane's place | 24 |
| 1200 to 1599 | Same, narrower panes | 16 |
| 840 to 1199 | Outputs on top, games and rundown under them | 16 |
| 600 to 839 | One column, side rail | 16 |
| Under 600 | One column, tab bar at the bottom | 16 |

600, 840, 1200 and 1600 are Material 3's window classes. 1200 and 1600 are also Ant's xl and xxl. 1920 is Fluent's top class.

## Controls

| | Mouse | Touch |
|---|---|---|
| Standard | 36 | 44 |
| Small | 32 | 44 |
| Row buttons, segments | 28 | 44 |

Apple's desktop default is 28 and its touch default is 44. Corners: 4 inside a control, 8 controls, 12 cards and menus.

## Color and accessibility

- Text 4.5:1 or better on every surface. Field, checkbox and switch edges 3:1 or better.
- One job per color: red on air, green ready, orange the main action, amber needs attention. Each also has words or an icon, never color alone.
- Every field has a visible label or an accessible name. Icon buttons are named. Focus is always visible. There is a skip link.
- Nothing depends on hover on a touch screen, and nothing covers a preview there.
- Messages stay up while pointed at or focused.
- Follows the system settings for reduced motion, more contrast and high-contrast colors.

## Sources

Apple HIG: Accessibility, Typography, Layout. Fluent 2: Layout. Ant Design: Grid. Material 3: window size classes (Android developer docs). Atlassian: Spacing, Grid. Carbon: Spacing, 2x Grid.
