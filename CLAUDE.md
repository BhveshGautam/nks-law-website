# NKS Law Offices website: Version B

## What this project is

The public website for **NKS Law Offices**, a newly founded Indian law firm (Advocates & Solicitors) led by **Adv N K Sharma**. It is a static website that will later be hosted on GitHub and Cloudflare Pages under its own domain. The domain and email are not bought yet; the website is finalised first.

There are two versions:

- **Version A** is the reference. It was built in Claude Artifacts and is frozen. Its exact code is `index.html` on the `main` branch of this repository.
- **Version B** is your work. Start from Version A's exact code and refine it on your own session branch, never on `main`.

## First thing to do

Before making any change, if `reference/version-a.html` does not exist on your branch, create the `reference/` folder and copy `index.html` from `main` to `reference/version-a.html` unchanged. Never edit anything in `reference/`. It exists so the owner can download both versions from your branch and open them side by side in a browser.

## Your brief for Version B

The owner wants to see **how much better you can make this website**. You have creative freedom over:

- layout and composition of every page and section
- visual design, illustration, imagery approach, typography details, spacing and motion
- the home page structure and the banner/slider treatment
- code quality, structure within the file, accessibility, performance and SEO basics (meta tags, headings, alt text)
- wording polish, as long as facts and meaning stay the same

The aim is a site that feels as established, simple and classy as the leading Indian law-firm websites the owner chose as references: jsalaw.com, lkslaw.com, khaitanandkhaitan.com, maheshwariandco.com and vaishlaw.com. Keep it understated and professional, not flashy.

Work in steps the owner can review. After each meaningful change, push your branch and tell the owner in plain, non-technical language what changed. The owner is not a developer. To preview, they open your branch on GitHub, download `index.html` and `reference/version-a.html`, and open both in a browser. Give the branch name each time.

## Fixed: do not change these

### Brand
- Firm name: **NKS LAW OFFICES**, with the tagline **Advocates & Solicitors**. Do not use "Legal Consultants".
- Logo: a navy rectangular badge with a thin gold frame and the letters **NKS**, where N and S are white and K is gold. The wordmark "NKS LAW OFFICES" is set in navy bold serif capitals, with "Advocates & Solicitors" in gold beneath a gold rule. See `nks-logo-reference.jpg`, which is low resolution: do not upscale it into the page. Version A redraws the badge as inline SVG.
- Colours: logo navy (about `#0d1f5c`, darker `#09174a`) and logo gold (about `#c4a24c`) on white. Version A uses a warm off-white (`#f6f4ef`) for alternating sections. You may refine tints and shades, but navy and gold on white stay the identity.
- Typography: a bold, classic serif for headings, close to the logo lettering (Version A uses Libre Baskerville), with a clean sans-serif for body text (Version A uses Lato). You may choose different Google Fonts in the same spirit.

### Practice areas: exactly these seven, in this order, with these names
1. Taxation
2. Commercial & Recovery Litigation
3. Insolvency & Debt Resolution (NCLT/DRT)
4. Corporate Disputes & Advisory
5. Consumer Law
6. RERA
7. Family Law

Do not add others. Arbitration was removed on purpose.

### Factual content (use only these facts)
- Founder & Managing Partner: **Adv N K Sharma**, BA LL.B, in practice since 1999 (27+ years), with experience before courts, regulatory authorities and with corporate clients.
- Partner, Litigation: **Deepak Gautam**, LL.M (Corporate & Finance Law), University of Westminster, London; LL.B; B.Com (Hons). He leads the litigation practice and the firm's case-management and technology systems.
- Offices: **New Delhi** (principal office), **Faridabad** (Haryana) and **Chandigarh** (for matters before the Punjab & Haryana High Court).
- New Delhi address: House No. 31, Upper Ground Floor, Pocket-2, Jasola, New Delhi 110025. Phone: 011-4603 2050. Hours: Mon–Sat, 10:00–19:00.
- Faridabad and Chandigarh: "Address shared on request" until the owner supplies details.
- Email: contact@nkslawoffices.com. This is provisional until the domain is bought; keep it in one obvious place in the code so it is easy to change.
- Courts and forums: Supreme Court of India; Delhi High Court; Punjab & Haryana High Court; Consumer Commissions (District, State and National); District and Commercial Courts, Delhi NCR; GST and Customs authorities; National Company Law Tribunal (NCLT); Debts Recovery Tribunal (DRT); Real Estate Regulatory Authority (RERA).
- Ways of working (from About us): partner-led; one point of contact per client; regular reporting; early risk review; discretion.
- Vision, Mission and the "A message from the founder" text in Version A are drafts awaiting the founder's approval. Keep their meaning; light polish is fine.

### Never invent
No testimonials, client names or logos, awards, rankings, case results, success rates, team sizes, years of the firm itself, or people. If a design needs content that does not exist, use a clearly marked placeholder and list it for the owner.

### Bar Council of India compliance (BCI Rules, Rule 36)
Indian advocates may not advertise or solicit work. So:
- Keep the **disclaimer gate** that every visitor must accept on entry. It has "I agree" and "I disagree" (leave the site), states no solicitation, no legal advice, no lawyer–client relationship and no liability, and gives New Delhi jurisdiction. It is remembered for the browser session.
- Keep the separate **Disclaimer** and **Privacy policy** pages, and the no-solicitation note in the footer.
- Keep the tone informational. No "Why choose us", no superlatives ("best", "leading", "top", "No. 1"), no calls to "hire us", no sales language.

### Pages and functions that must keep working
- Pages: Home, About us, Practice areas, Our team, Contact us, Disclaimer, Privacy policy, with the same menu items. Version A switches pages with hash links (`#about`, `#practice-areas`, `#team`, `#contact`, `#legal-disclaimer`, `#privacy`). You may improve this, but it must still work as a static site with no server rules.
- Our team: partners shown large with full bios; associates in a photo grid. Every person supports a photo file (for example `images/team/nk-sharma.jpg`) and falls back neatly when there is no photo. The four associate cards are placeholders until real details arrive.
- Contact: office cards, plus a "Write to us" form that opens a pre-filled email in the visitor's email app (mailto). No server is involved.
- Responsive from 360 px phones to large desktops. Version A keeps the menu on one line on phones.
- Keyboard accessible, with visible focus and sensible contrast.

## Technical rules
- **Static only:** HTML, CSS and plain JavaScript that run in the browser. No server code, database, API, backend or form service.
- **Keep it a single `index.html` for now.** Images will go in an `images/` folder. Splitting files is decided at the end.
- **No build step, frameworks, npm packages or CDN libraries** (no React, Tailwind, Bootstrap, jQuery, animation libraries and so on) without the owner's explicit approval. Google Fonts is allowed.
- No analytics, trackers, cookies, chat widgets or third-party embeds without approval.
- It must deploy to Cloudflare Pages as plain files with no build command.

## Ask the owner first before you
- add any library, framework, build tool or third-party service
- add a new page, feature or section type that Version A does not have (blog, articles, careers, maps, WhatsApp button, and so on)
- add or change any fact, figure, name, qualification or address
- touch anything in `reference/`
- merge into `main`, push to `main`, or open a pull request
- deploy or publish anything, or set up Cloudflare or any other host

## Known issue in Version A
The home page says "10 forums", but the courts and forums list has nine items, because Arbitral tribunals was removed along with Arbitration. In Version B, make the figure match the list (9).

## Outstanding (waiting on the owner)
1. Team members' details and photos: name, designation, qualifications, Bar Council enrolment (state and year), short bio, formal photo.
2. Faridabad and Chandigarh addresses and phone numbers.
3. Confirmation that the Jasola address and phone number are NKS Law Offices' own.
4. The founder's approval of the founder's message, Vision and Mission.
5. Optional banner photos (office, court, team) to replace the illustrations.
6. The original high-resolution logo file (the reference image is only 755×134 px), then a favicon.
7. The final domain and email IDs.
