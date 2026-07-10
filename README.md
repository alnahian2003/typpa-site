# typpa-site

Landing page for [Typpa](https://github.com/alnahian2003/typpa) — a free browser
extension that turns any webpage into your typing tutor.

One self-contained `index.html`. No build step, no dependencies.

## Deploy on GitHub Pages

1. Push this repo to GitHub (e.g. `alnahian2003/typpa-site`).
2. Repo **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`**.
3. Done — the site serves at `https://alnahian2003.github.io/typpa-site/`.

## When store listings go live

Open `index.html` and fill in the `STORE_LINKS` constants at the top of the
`<script>` block — the install buttons (and the browser auto-detection) pick
them up automatically. While a link is `null`, buttons fall back to the GitHub
repo's install instructions.
