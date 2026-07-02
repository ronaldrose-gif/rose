# Sisters of the Cross of Chavanod — Website Redesign

A modern, animated, mobile-friendly redesign of sisterscrosschavanod.org.

## What's inside
- `index.html` – Home
- `about.html` – Who Are We?
- `heritage.html` – Our Heritage & Spirituality
- `services.html` – Ministries (Formation, Education, Health, Social Apostolate, Pastoral Work…)
- `leadership.html` – General Team, Provinces, Delegations
- `gallery.html` – Photo gallery
- `join-us.html` – Vocations & Lay Association
- `contact.html` – Contact form + map
- `css/style.css` – all styling (single stylesheet, CSS variables at the top)
- `js/main.js` – navigation, scroll animations, quote slider, accordion, counters

## Design
- Palette: deep wine `#5C1A2B`, aged gold `#B7862C`, parchment `#F4ECDA`, ink `#2B1B14`, sage `#6E7857`
- Fonts: Cormorant Garamond (headings) + Karla (body), loaded from Google Fonts
- Signature motif: a simple cross mark used as a divider/bullet throughout
- Animations: hero entrance, scroll-reveal on every section, floating photo collage, animated counters, quote carousel, hover lifts — all respect `prefers-reduced-motion`

## How to use it
1. Unzip the folder.
2. Open `index.html` directly in a browser to preview everything (needs an internet connection to load Google Fonts and the placeholder photos, which currently point back to the original site's image URLs).
3. Before going live:
   - Replace the images in the `<img src="https://sisterscrosschavanod.org/...">` tags with your own hosted images (download them into an `/images` folder and update the paths).
   - Update the placeholder phone number, email and Google Map embed in `contact.html`.
   - Fill in the wider News & Events list, full leadership roster, and full photo gallery with your latest content.
   - Swap the `#` gallery links for real lightbox targets or full-size images if desired.
4. Upload the whole folder to your web host, keeping the `css/` and `js/` folders alongside the HTML files.

No build tools, frameworks, or server are required — it's plain HTML/CSS/JS and works on any standard web host.
