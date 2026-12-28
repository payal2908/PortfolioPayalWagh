# Payal Wagh — Developer Portfolio

A responsive, single-page developer portfolio built with HTML, CSS and vanilla JavaScript. It is designed for static hosting on GitHub Pages and does not require a build step or paid service.

## Run locally

### Option 1: Open directly
Open `index.html` in a browser. All core functionality works without a development server.

### Option 2: Run a local server (recommended)
From this folder run:

```bash
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Publish with GitHub Pages

1. Create a GitHub repository named `payal-wagh.github.io` (replace `payal-wagh` with your exact GitHub username). This creates a user-site URL: `https://YOUR-USERNAME.github.io/`.
2. Copy the contents of this folder into the repository root. Keep `index.html` at the root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then click **Save**.
6. Wait for the Pages deployment to finish. Your site will be available at `https://YOUR-USERNAME.github.io/`.

### Git commands
Run these commands inside this project folder after creating the empty GitHub repository:

```bash
git init
git add .
git commit -m "Create personal developer portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
```

For future updates:

```bash
git add .
git commit -m "Update portfolio"
git push
```

GitHub Pages automatically republishes after a successful push to the configured branch.

## Before publishing

- Confirm the experience headline. The supplied resume states **5.6 years**; the portfolio currently uses that figure rather than rounding it to 6.
- Add your GitHub profile URL when available. No GitHub URL was present in the supplied resume, so no placeholder link is exposed publicly.
- The resume PDF is included at `assets/Payal-Wagh-Resume.pdf`.
- Certification names were not present in the supplied resume. Add verified names/dates before replacing the note in the Education section.
- The contact CTA uses `mailto:`. A working form needs a backend or a supported form service; no non-working demo form is shown.
- Project cards describe employer work. No source-code or live-demo links are fabricated.

## Project structure

```text
payal-portfolio/
├── index.html
├── styles.css
├── script.js
├── README.md
└── assets/
    ├── favicon.svg
    └── Payal-Wagh-Resume.pdf
```
