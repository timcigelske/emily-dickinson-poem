# About Me — Personal Site

A clean, fast, single-page "About Me" website built with plain HTML, CSS, and
JavaScript. No frameworks, no build step — ready to deploy to
[Netlify](https://www.netlify.com/) in seconds.

## Features

- ⚡ Zero-build static site (just HTML/CSS/JS)
- 🌗 Light/dark mode toggle with system-preference detection and persistence
- 📱 Fully responsive layout
- ♿ Accessible markup and reduced-motion support
- 🔒 Sensible security & caching headers via `netlify.toml`

## Files

| File           | Purpose                                  |
| -------------- | ---------------------------------------- |
| `index.html`   | Page structure and content               |
| `styles.css`   | Styling and theming                      |
| `script.js`    | Theme toggle and footer year             |
| `netlify.toml` | Netlify build/publish + headers config   |
| `_redirects`   | SPA-style routing / fallback             |

## Customize

Edit `index.html` and replace the placeholders:

- `Your Name` and the `YN` initials (hero, nav brand, footer)
- The tagline and About paragraph
- Skills in the `.skills` list
- Project cards (titles, descriptions, links)
- Contact links (`mailto:`, GitHub, LinkedIn)

Tweak colors via the CSS custom properties at the top of `styles.css`
(`--accent`, etc.).

## Deploy to Netlify

### Option A — Connect the repo (recommended)
1. Push this repo to GitHub.
2. In Netlify: **Add new site → Import an existing project**.
3. Select the repo. No build command is needed; publish directory is `.`.
4. Deploy.

### Option B — Drag & drop
Drag the project folder onto the Netlify **Sites** dashboard.

### Option C — Netlify CLI
```bash
npm install -g netlify-cli
netlify deploy --prod
```

## Local preview

Open `index.html` directly in a browser, or run a tiny static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
