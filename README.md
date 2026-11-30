# SpecTrim prototype

A single self-contained page (`index.html`): the React app is compiled and inlined, so there is no build step.
Fonts (IBM Plex Sans and Mono, Material Symbols) load from Google Fonts, so it needs an internet connection.
State resets on reload; nothing is saved.

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Deploy
- **GitHub Pages:** push to a repo, then Settings > Pages > Deploy from a branch > `main` / root.
- **Netlify or Vercel:** import the repo; no build command, publish directory is the repo root.

## Note
This is the compiled output only. The original JSX source is not in this repo.
