# Claudia’s Dry Cleaners — local preview checks

Preview: http://127.0.0.1:8765/

To restart the preview, double-click `preview.command` in the project folder. The server binds only to 127.0.0.1.

## Browser checks

- Tested at actual CSS viewport widths of 1440px and 390px. Adjusted the browser viewport override to account for its existing 110% zoom.
- At 1440px: document width 1440px; at 390px: document width 390px. No horizontal overflow or offscreen page elements at either width.
- Visually inspected the desktop hero and contact area, and the mobile hero, stacked service cards, and contact area. Image loaded successfully; mobile email remained within the viewport.
- Services and Find us navigation updated to the correct section anchors and scrolled to their sections. Home anchor and keyboard-activated skip link worked.
- Tab focused the skip link with a visible solid outline. Links use native keyboard-accessible anchors and CSS focus indicators; reduced motion is respected. Semantic header, navigation, main, sections, headings, address, figure, and footer are present.
- All four phone anchors target `tel:+15162469797`. The email targets `mailto:Phyllis.fine02@gmail.com`, preserving supplied capitalization. Directions target Google Maps with the full supplied street address. Link destinations were inspected without placing calls, sending email, or contacting the business.
- Browser console: no errors or warnings observed.
- Text/background contrast checked for navy/ivory, body text/ivory, sage/ivory, and light text/navy; all exceed WCAG AA 4.5:1 for normal text. This was a focused check, not a full assistive-technology audit.

## Content and privacy

- Verified business name, dry cleaning and tailoring, phone, public email, and address against the supplied East Meadow Chamber listing: https://eastmeadowchamber.com/manage-listings/claudias-dry-cleaners/
- Used the user’s corrected spelling of Hempstead Turnpike; the Chamber page spells it “Tuenpike.”
- Prominent unofficial concept banner and portfolio/non-affiliation footer. The original local SVG illustration is labeled “Illustrative image—not the business’s work.”
- No prices, turnaround promises, guarantees, history, reviews, credentials, or opening hours added.
- No JavaScript, forms, trackers, third-party fonts, remote images, or embedded maps. External links make no requests until followed. Robots noindex/nofollow/noarchive and no-referrer metadata are included.
- Initial build remained local. Subsequently, the user requested GitHub and Netlify setup: source is now intended for the public GitHub repository, with an empty, unpublished Netlify project. No deployment, publication, or business outreach. No README was added.
