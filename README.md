# nks-law-website
NKS Law Offices website

## Files

- `index.html`: the website (Version C on this branch, a refinement of Version A). It is a single file and needs no build step.
- `reference/version-a.html`: Version A, unchanged, for comparison.
- `reference/version-b.html`: Version B, unchanged, for comparison.
- `DESIGN.md`: the design rules for Version C.
- `design/refinement/`: the homepage preview and comparison images approved before the full build.
- `nks-logo-reference.jpg`: low-resolution logo reference.

## Previewing

Download `index.html` and open it in a browser. To compare, download `reference/version-a.html` as well and open it in another tab.

## Updating the site

**Email address and phone number.** These are set once, near the top of the script at the bottom of `index.html` (look for `FIRM CONTACT DETAILS`). Every email and phone link on the site is filled in from there.

**Photos and logo.** Create an `images/` folder next to `index.html` and add files with these names. Each appears automatically once the file is there; until then, the drawn badge, initials, silhouette or banner illustration is shown.

| What | File name | Suggested size |
|---|---|---|
| Original logo (badge and wordmark together) | `images/logo.png` | transparent background, about 1500 × 270 px |
| Adv N K Sharma | `images/team/nk-sharma.jpg` | upright 4:5, e.g. 1200 × 1500 px |
| Deepak Gautam | `images/team/deepak-gautam.jpg` | upright 4:5 |
| Associates 1–4 | `images/team/associate-1.jpg` … `associate-4.jpg` | upright 4:5 |
| Banner slides 1–3 (office, court) | `images/banner/slide-1.jpg` … `slide-3.jpg` | wide, e.g. 2400 × 1200 px |

Banner photos are darkened on the left so the text stays readable. The tab icon (favicon) is a temporary drawing of the badge; replace it once the original logo file is available.

**Associates.** Their four placeholder cards are in the `TEAM` list in the script of `index.html`. Replace "Team member", "Advocate" and "Qualifications" with real details, and delete each card's `ph:1` mark; the sample-cards note on the team page disappears once no card has it.

**Faridabad and Chandigarh addresses.** These are in the `OFF` list in the script, currently "Address shared on request."
