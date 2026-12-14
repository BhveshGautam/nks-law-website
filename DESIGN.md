# NKS Law Offices: design rulebook

The design rules for the NKS Law Offices website (Version C onwards). It follows the nine-section structure of the Awesome DESIGN.md collection. `CLAUDE.md` holds the facts and compliance rules; this file holds the visual rules. If the two ever disagree, `CLAUDE.md` wins.

Status: **foundations agreed; creative direction not yet chosen.** Sections marked *(direction)* are filled in once the owner picks one of the three directions in `design/directions/`.

---

## 1. Visual theme and atmosphere

- **Character:** an established Indian chambers practice. It should feel quiet, exact, unhurried and confident, closer to a well-set legal document or a letterhead than to a marketing page.
- **Register:** informational, never promotional (Bar Council of India Rules, Rule 36). The design must not sell. It presents the firm, its areas of practice, its people and how to reach it.
- **One bold move per screen.** Spend boldness in a single place (scale of type, a framed field or an architectural image) and keep everything around it plain.
- **Earned decoration only.** Every ornament must come from the brand (the badge's double gold frame, the gold rule under the wordmark) or from Indian civic architecture. There are no generic icons, stock illustrations or abstract blobs.

## 2. Colour palette and roles

| Token | Hex | Role |
|---|---|---|
| `--navy` | `#0d1f5c` | Logo navy. Headings, primary text links, primary buttons, the badge. |
| `--navy-2` | `#09174a` | Deep fields (hero bands, footer). |
| `--navy-3` | `#06103a` | Gradient floor on deep fields only. |
| `--gold` | `#c4a24c` | Logo gold. **Lines only** on white: rules, frames, underlines, focus rings. Never small text on white (contrast 2.4:1). |
| `--gold-ink` | `#7d6118` | Gold for small text on white or stone (contrast 5.8:1 on white, 5.3:1 on stone). |
| `--gold-lt` | `#dcc07a` | Gold text on navy (contrast 9.6:1). |
| `--ink` | `#1b1f2e` | Body text. |
| `--muted` | `#585c69` | Secondary text, labels (contrast 6.6:1 on white). |
| `--paper` | `#ffffff` | Default ground. |
| `--stone` | `#f6f4ef` | Alternating sections; the brand's warm off-white. |
| `--rule` | `#dcd6c8` | Hairlines between items. |

Rules:
- Navy and gold on white is the identity. No other hues: no blue accent, red or green, except form error text, which uses `#a3261b` on white.
- Gold covers less than about 5% of any screen.
- All colours are tokens. There are no raw hex values in component styles (apart from inside the logo SVG, which is artwork).

## 3. Typography rules

- **Logo lettering:** the wordmark and badge are always set in **Libre Baskerville 700**, whatever the text faces, because they are artwork.
- **Headings:** one bold, classic serif *(direction)*. Weight is 600–700 at display sizes; an italic of the same face may carry one emphasised phrase per heading.
- **Body:** one clean sans-serif *(direction)*. Size 16–17 px on phones and 17–19 px for lead paragraphs. Line height is 1.6, and measure is 60–75 characters.
- **Scale:** display headings use `clamp()`, about 44 px on a phone to about 100 px on a large desktop; section headings run 28–40 px.
- **Capitals:** use letter-spaced capitals sparingly, for at most one role (for example the menu, or corner labels), never for running labels above every heading.
- **Figures and dates:** "since 1999", "27+ years". Never imply that the firm itself is older than it is.
- **Punctuation:** curly quotes, a real ampersand in names, and "&" kept exactly as the practice-area names have it.

## 4. Component stylings

- **Brand lock-up:** badge plus wordmark plus a gold-ruled tagline, unchanged from Version A's redraw. It needs at least 12 px clear space and is never stretched, recoloured or set on a busy image.
- **Menu:** five items, in the order Home, About us, Practice areas, Our team, Contact us. The current page is marked with a gold underline, never by colour alone. It stays on one line from 360 px upward.
- **Links:** text plus a 1.5 px gold underline; the underline thickens or darkens on hover. Arrow glyphs are not used by default.
- **Buttons:** square corners. Primary is navy fill with white text. Secondary is a 1 px navy outline. On navy, the outline is gold. Each needs a visible pressed (`:active`) state.
- **Focus:** a 2 px gold outline with 3 px offset (navy on gold or light grounds where needed). It is always visible and has no transition.
- **Lists of practice areas:** a ruled register (hairline between items). Numbering appears only where order matters; the seven areas are not a sequence.
- **Disclaimer gate:** a modal dialog using the site's own type and colours. "I agree" is the primary button and "I disagree" the secondary. Its wording stays as approved.
- **Portraits:** a fixed ratio of 4:5. With no photo, a neutral navy-on-stone fallback with the person's initials or silhouette, never a stock face.

## 5. Layout principles

- A 12-column grid, maximum content width 1440 px, outer padding `clamp(20px, 5.2vw, 88px)`.
- Spacing follows a 4 px base: 4, 8, 12, 16, 24, 32, 48, 64, 96, 128.
- Asymmetry is preferred to centring for content; centring is kept for short ceremonial moments (the gate, a quotation).
- Vary section structure down the page; the same "heading + three cards" block never appears twice in a row.
- No "Why choose us", testimonials, client logos, counters that animate, awards or rankings.

## 6. Depth and elevation

- The site is flat. Depth comes from ground changes (white, stone, navy) and hairlines, not shadows.
- The single permitted shadow is a soft one under the sticky header after scrolling, and under the gate dialog.
- No glass effects, blurs or gradients on text. A gradient is allowed only as a subtle light-fall on deep navy fields.

## 7. Do's and don'ts

**Do**
- Keep every fact exactly as `CLAUDE.md` states it, and mark missing content as a clearly labelled placeholder.
- Show courts and forums as a plain list of nine.
- Keep the email address in one place in the code (`SITE.email`).
- Test with keyboard only, at 200% zoom and with reduced motion.

**Don't**
- Use superlatives ("best", "leading", "top", "No. 1"), calls to hire, or sales wording.
- Invent people, figures, results, years of the firm, clients or awards.
- Add pages, features, libraries, trackers or third-party embeds without the owner's approval.
- Remove an element only because a design checker calls it common. Judge each one on whether it serves NKS.

## 8. Responsive behaviour

- Check at 320, 360, 390, 768, 1024, 1440 and 1920 px. No horizontal scrolling at any width.
- On phones, the brand sits above a one-line menu. Touch targets are at least 44 px high.
- Display type steps down with `clamp()` and never wraps to more than five lines on a 390 px screen.
- Images use `srcset` and sizes, with `width`/`height` attributes set to prevent layout shift.

## 9. Agent prompt guide

When generating or changing pages for this site:
1. Read `CLAUDE.md`, then this file.
2. Use only the tokens in section 2 and the faces in section 3.
3. Motion: transitions of 150–250 ms on hover and focus with ease-out; slides crossfade over 600–900 ms; nothing moves on its own except an optional, pausable banner; `prefers-reduced-motion` turns all of it off.
4. After a change, render desktop (1440) and phone (390) screenshots and compare them with the previous version before reporting.
5. Run the accessibility check (axe, zero violations) and the overflow check at every width in section 8.
