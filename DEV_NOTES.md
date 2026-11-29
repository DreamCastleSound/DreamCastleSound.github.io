# Dream Castle Sound — Site Architecture & Cheat Sheet

## What This Project Is
A Quarto static website (`dreamcastlesound.github.io`) designed to publish DSP notes, audio experiments, and Jupyter Notebooks (`.ipynb`), styled with a skeuomorphic studio-desk aesthetic (wood-grain background, Wave Candy style slate-blue glass navbar, elevated white paper content column, and matte sidebar).

## File Map (What Everything Does)
- `_quarto.yml` — Master control panel: sets the `cosmo` base theme, links `styles.scss`, and defines the top navigation bar (`Home`, `DSP Notes`, `Plugins`). **Note:** Editing `_quarto.yml` requires restarting `quarto preview` (`Ctrl + C`, then `quarto preview`).
- `styles.scss` — Custom CSS/SCSS styling:
  - `body`: Wood-grain background (`images/wood.jpg` or CSS fallback).
  - `.navbar`: Muted dark slate-blue (`#233142`) with a 50% horizontal Wave Candy glass sheen and drop shadow.
  - `main.content`: Elevated white paper card for reading text and notebooks.
  - `#quarto-margin-sidebar`: Separate matte floating panel for the "On this page" Table of Contents.
- `index.qmd` — Homepage manifesto.
- `blog.qmd` — Auto-updating listing page that pulls every `.qmd` and `.ipynb` file inside the `posts/` folder.
- `plugins.qmd` — Showcase page for future VST3 plugins.
- `posts/` — Drop new `.qmd` articles or `.ipynb` Jupyter Notebooks here. Every file needs a top YAML block (`title`, `date`, `categories`) and a **blank line before any `#` headings**.
- `_backup/` — Ignored by Quarto (starts with `_`). Holds backup themes like `styles-dark.scss`.
- `.github/workflows/publish.yml` — GitHub Actions recipe that automatically runs `quarto render` and deploys to the `gh-pages` branch whenever changes are pushed to `main`.

## Common Commands (Run in VS Code Terminal: `Ctrl + ` `)
- **Preview locally:** `quarto preview` (Stop with `Ctrl + C`)
- **Publish live:** Save files -> Source Control tab (`Ctrl + Shift + G`) -> Commit message -> **Commit** -> **Sync Changes**.
- **Check local Git identity:** `git config user.name` and `git config user.email` (set locally so personal GitHub username stays off commits).

## Future Roadmap
1. Replace CSS wood gradient in `styles.scss` with a real texture at `images/wood.jpg`.
2. Add zero-friction comments via **Cusdis** (`comments.html` + `posts/_metadata.yml`) so readers can comment with just a nickname/email.
3. Keep this exact Git push workflow when migrating to a custom domain / Linux server later (via Cloudflare Pages or Coolify/SSH rsync).