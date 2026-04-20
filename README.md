# Typographical Hierarchies — HCI 472

**Student:** Dinesh Reddy Revunuru
**Course:** HCI 472 — Design Fundamentals II
**Week:** 4 · **Due:** Apr 20, 2026, 11:59 PM

## Files
- `index.html` — Landing page
- `playfair-source-sans.html` — Two typefaces: Playfair Display + Source Sans 3 (Perfect Fourth)
- `manrope-only.html` — One typeface: Manrope (Augmented Fourth, weight-driven)
- `oswald-lora.html` — Two typefaces: Oswald uppercase + Lora (Major Third)
- `styles.css` — Shared styles

## Stack
- Bootstrap 5.3.3 (CSS only, via CDN) — for layout utilities
- Google Fonts (CDN) — Playfair Display, Source Sans 3, Manrope, Oswald, Lora
- No JS dependencies

## Local Preview
```
python3 -m http.server 8000
# → http://localhost:8000/
```

## Hosting options
1. **DePaul studentweb** — `studentweb.cdm.depaul.edu/~<depaul-id>/hci472/type-hierarchies/` (SFTP upload)
2. **GitHub Pages** — push to repo, enable Pages
3. **Netlify drop** — drag folder into netlify.com/drop

## Submission Checklist
- [ ] All 4 HTML files uploaded and publicly accessible
- [ ] Each page verified on desktop + mobile
- [ ] Live URL pasted into Word doc → D2L submission folder
- [ ] Same URL posted to discussion board with short reflection
- [ ] Ready to articulate design choices for Apr 21 class critique

## Design rationale
- **Playfair & Source Sans:** Classic editorial pairing. Playfair's high-contrast serif for display, Source Sans 3's neutral sans for body readability at 16px.
- **Manrope Only:** Hierarchy built entirely from size + weight (200→700). Tests whether the scale alone carries reading order without color or case changes.
- **Oswald & Lora:** Condensed uppercase display against a literary serif body. Italic hyperlink breaks pattern to signal interactivity.
