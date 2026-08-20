# Beauty Box Corporate Website

Corporate website for Beauty Box: your gateway to Korean beauty in Southeast Asia. A B2B market-entry platform (FDA registration, import, distribution, retail, marketing) with B2C retail warmth.

## Structure

- `index.html` - the complete website. Single self-contained file: all CSS, JavaScript, the duck logo, partner logos, outreach photos, and the store map are embedded. No build step, no dependencies to install. Satoshi loads from the Fontshare CDN, and two icons in the "By the Numbers" section load from a CDN with built-in SVG fallbacks.
- `assets/beautybox-duck.png` - transparent duck logo, kept for future edits.

## Run locally

Open `index.html` in any browser. No server required.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Settings, then Pages.
3. Under "Build and deployment", set Source to "Deploy from a branch", pick `main` and `/ (root)`, then Save.
4. The site goes live at `https://YOUR-USERNAME.github.io/YOUR-REPO/` in a minute or two.

## What is already wired in

- Contact: store address, beautyboxph2026@gmail.com, +63 927 328 3454
- Social links: Facebook, Instagram, TikTok, Shopee (contact section and footer)
- Store map image linked to the Google Maps pin for Ayala Malls Central Bloc
- Trust section: four credibility cards plus BRK Foundation, FDA Philippines, Ayala Malls Central Bloc, and University of the Visayas logos in full color
- Social Impact: six-tile photo collage rotating through twelve BRK Foundation outreach photos

## Still to do before launch

- Connect the contact form to an email service (currently front-end validation only)
- Optional: swap the market entry route illustration for the generated flying-duck video
