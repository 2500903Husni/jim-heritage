# Roots of Heritage — Jemaah in Motion
This is a buildless static web exhibition. Start a local server inside the extracted folder (e.g. python -m http.server 8000) and open http://localhost:8000. Data is loaded from JSON, so opening index.html directly as a file won't work reliably.

## Content and design
- data/plants.json — 25 plant records, English & Riau Malay (Melayu Riau) descriptions, image paths, references, dates, verification flags, and optional interactive anatomy.
- data/project.json — project stage, title, heritage reference, timeline, optional real before/after photographs and video.
- data/team.json — team members and acknowledgements.
- assets/ — optimized WebP photographs/illustrations.
- css/style.css — styles and animation.
- js/app.js — navigation, rendering, search, language toggle, plant dialogs and interactive components.

All image paths in JSON are relative to the published website, such as assets/plant-name.webp. Add actualPhoto and plantingDate to plants.json when available; use verified only once the specimen has been confirmed. Add beforePhoto and afterPhoto in project.json after documenting the site. Add team members as objects with name, role, roleId, photo. Add verified sources and avoid health treatment claims.

For Netlify, upload the extracted contents to your own repository root; publish directory is .. Build command is blank. Deploy the same project on every update to keep its QR URL unchanged.
