# sibhah.com

Public repo `qazwini/sibhah-web`, served by GitHub Pages from `main`; pushing publishes. It sits in `web/` of the private
app repo, which ignores it. DNS for sibhah.com is on Cloudflare.

Plain HTML and CSS with no build step: the home page (`index.html`) and privacy and terms (`terms/index.html`).
The layout follows nafilah.app (`~/Developer/nafilah/web`). No JavaScript, web fonts or third-party requests.

- The header and footer are repeated in both pages; change both.
- Keep the URL `/terms/`: it is meant for the App Store privacy policy link. Update its date when the text changes.
- When the app is out: swap "Coming soon" for the App Store badge and turn on the Safari banner. Both are in comments
  in `index.html`.
- `assets/phone.webp` is `App Store/screenshots/1-tasbih.png` from `~/Documents/Projects/Sibhah/` inside Nafilah's
  iPhone frame (screen at +75+66), 900 px wide. `assets/social.png` is the link preview image.
- Preview: `python3 -m http.server 8000 -d web` from the repo root.
