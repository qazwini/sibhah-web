# sibhah.com

Public repo `qazwini/sibhah-web`, served by GitHub Pages from `main`; pushing publishes. The app is a
separate private repo in `../ios`. DNS for sibhah.com is on Cloudflare.

Plain HTML and CSS with no build step: the home page (`index.html`) and privacy and terms (`terms/index.html`).
The layout follows nafilah.app (`~/Developer/nafilah/web`). No JavaScript, web fonts or third-party requests.

- The header and footer are repeated in both pages; change both.
- Keep the URL `/terms/`: it is meant for the App Store privacy policy link. Update its date when the text changes.
- The App Store button is on, by the owner's choice, since before the release; its link gives a 404 until the app is out.
  When it is out, turn on the Safari banner too (in a comment in `index.html`).
- `assets/phone.webp` is `App Store/screenshots/1-tasbih.png` from `~/Documents/Projects/Sibhah/` inside Nafilah's
  iPhone frame (screen at +75+66), 900 px wide. `assets/social.png` is the link preview image.
- Preview: `python3 -m http.server 8000` from this folder.
