# NKS Law Offices: design rulebook

The visual rules for Version C. It follows the nine-section structure of the Awesome DESIGN.md collection. `CLAUDE.md` holds the facts and compliance rules; this file holds the visual rules. If they disagree, `CLAUDE.md` wins.

**Direction: refine Version A, do not reinvent it.** Version A (`reference/version-a.html`) is the visual and structural foundation. Version B (`reference/version-b.html`) is a reference only for technical, accessibility and factual corrections. Where a design skill's advice conflicts with Version A's identity, Version A wins.

Status: approved and built in `index.html`. The approved homepage preview is in `design/refinement/`.

---

## 1. Visual theme and atmosphere

- Version A's idea stays: **the firm's own letterhead**. A white header with navy serif capitals and a gold rule, a navy three-slide banner, then calm white and stone bands.
- The character to keep is formal, restrained and clear. It is informational, never promotional (Bar Council of India Rules, Rule 36).
- Refinement means better proportions, type, alignment, illustration finish and states. It does not mean new concepts, themes, layouts or sections.

## 2. Colour palette and roles

All values come from Version A. Only the small-text gold and some greys are deepened, so that they pass contrast checks.

| Token | Hex | Role |
|---|---|---|
| `--navy` | `#0d1f5c` | Logo navy. Headings, banner, page title bands, the "All practice areas" tile. |
| `--navy-2` | `#09174a` | Courts band and footer. Text on gold buttons. |
| `--gold` | `#c4a24c` | Logo gold. Rules, header underline, button fill, borders, bullets. Not used for small text on white. |
| `--gold-lt` | `#e3c77e` | Gold text on navy (9.3:1). |
| `--gold-ink` | `#83651a` | Gold for small text on white and stone (5.8:1 and 5.0:1). Replaces A's `#9a7a28`, which failed at 4.0:1 and 3.7:1. |
| `--ink` | `#23201f` | Body text (A's warm near-black). |
| `--soft` | `#5f5853` | Secondary text. |
| `--alt` | `#f6f4ef` | Stone for alternating bands (A). |
| `--line` / `--line-2` | `#e3dfd5` / `#d3cdbf` | Hairlines. |
| `--on`, `--on-soft`, `--on-mute` | `#f7f5ef`, `#d3d9ec`, `#a9b3d6` | Text on navy. |

Automatic dark mode follows the visitor's system setting, as in Version A, using A's dark colours (page `#0e1220`, alternate bands `#161b2c`, text `#eeeae6`, secondary `#b3aba5`, gold text `#e3c77e`). The navy banner, title bands, courts band, footer and illustrations stay the same in both modes. There is no manual switch.

## 3. Typography rules

- Keep A's faces: **Libre Baskerville 700** for headings and the wordmark, and **Lato** (400/700) for text. A design checker flags Lato as over-used; it stays, because it is part of A's identity.
- Scale:
  - banner headings 34–52 px;
  - section headings 28–38 px;
  - card headings about 19 px;
  - body 17 px;
  - lead 18–20 px;
  - labels 14.5–15 px.
- Fix A's inverted hierarchy, where the lead paragraph was greyer than the body text: the lead now uses the main text colour.
- The banner label ("Advocates & Solicitors", "Courts & forums", "Our offices") stays in gold Libre Baskerville, with a short gold rule before it.
- Practice-area names are set exactly as `CLAUDE.md` fixes them, in title case.

## 4. Component stylings

- **Logo:** A's badge is unchanged: white inner gap, gold frame, navy field, N and S in white, K in gold. The tagline gains the gold rules on either side, as in the original logo artwork.
- **Header:** sticky, white, with a 3 px gold bottom rule (A). Its edges align with the page content. The current page is bold with a gold underline (A), and the underline also draws in on hover.
- **Buttons:** A's gold-filled primary button and outlined secondary, now with hover, pressed and focus states.
- **Text links:** "About the firm →" style (A's arrows are kept), set as a navy link on a gold underline.
- **Slider controls:** A's previous / dots / next row, centred. Chevrons are drawn as crisp icons, and a **pause** button is added, since automatic slides need one under WCAG 2.2.2.
- **Practice tiles:** A's 4 × 2 grid of seven areas plus the navy "All practice areas" tile.
  - The icons are redrawn on one grid with one line weight.
  - Titles reserve two lines, so the descriptions align.
  - A thin gold rule draws in on hover.
- **Portraits:** A's navy 4:5 frames with a gold inner line and initials. Placeholder silhouettes are redrawn more finely.
- **Courts list:** A's two-column list. Gold markers become small diamonds, and sub-labels ("District, State and National") replace the dash.
- **Office cards:** A's gold-topped cards. Contact rows sit on a common baseline, and the address breaks at sensible points.

## 5. Layout principles

- Homepage order stays exactly as in A:
  1. slider;
  2. "A partner-led law firm" with the figures;
  3. message from the founder;
  4. practice areas;
  5. our team;
  6. courts and forums;
  7. offices;
  8. footer.
- One content width (1200 px) shared by header, banner and every band, so all left edges align.
- Band spacing is 56–104 px, one column gap is used throughout, and the founder portrait is capped so it no longer dominates.

## 6. Depth and elevation

Flat, as in A. Depth comes from navy, white and stone bands and from hairlines. There are no shadows, apart from the soft floor shadow drawn inside the illustrations.

## 7. Do's and don'ts

**Do**
- Correct "10 forums" to **9 forums**.
- Remove "full-service".
- Keep every fact as `CLAUDE.md` states it.
- Carry over Version B's functional and accessibility fixes:
  - disclaimer dialog behaviour;
  - skip link;
  - one main heading per page;
  - page titles and meta description;
  - static HTML content for search engines;
  - form validation;
  - photo auto-detection;
  - the single email setting.

**Don't**
- Add sections, themes, layouts, features or libraries without the owner's approval.
- Remove one of A's elements only because a checker calls it common (arrows, Lato and the icon tiles stay).
- Use superlatives or sales language, or invent people, figures or results.

## 8. Responsive behaviour

- Check at 320, 360, 390, 768, 1024, 1440 and 1920 px, with no horizontal scrolling.
- On phones, the logo sits above A's one-line menu, which now fits without scrolling from 360 px up.
- In the banner on phones, the illustration sits above the text (A), and the buttons share the width.
- Practice tiles become one column, team portraits two columns, and courts one column.

## 9. Agent prompt guide

1. Read `CLAUDE.md`, then this file, then `reference/version-a.html`.
2. Change Version A's code in place, keeping its structure and class names. Do not start from Version B's markup.
3. Motion follows the Animate guidance:
   - hover and focus transitions take 150–300 ms, using ease-out;
   - the slider keeps A's sideways slide every 7 seconds, and pauses on hover, on focus and with the pause button;
   - reduced motion turns all of it off.
4. After each change, render desktop (1440) and phone (390), compare them with Version A side by side, and run axe (zero violations).
