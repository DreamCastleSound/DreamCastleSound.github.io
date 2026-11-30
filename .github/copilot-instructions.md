# Copilot Instructions: Dream Castle Sound Website

Welcome, Copilot! This file serves as your persistent memory and cheat sheet for how the **Dream Castle Sound** website (`dreamcastlesound.github.io`) works, how it's styled, and how to build/preview it.

---

## 1. Project Overview & Aesthetic
- **Technology Stack:** [Quarto](https://quarto.org/) static site generator, Markdown/Jupyter (`.qmd`, `.ipynb`), SCSS styling, GitHub Pages.
- **Visual Theme:** Skeuomorphic studio-desk aesthetic.
  - Wood-grain background texture/gradient (`styles.scss`).
  - Muted dark slate-blue glass navbar (`#233142`) with a Wave Candy style sheen.
  - Elevated white paper content column for readability.
  - Matte floating Table of Contents sidebar.

---

## 2. File Map & Architecture
- **[_quarto.yml](</_quarto.yml>)** — Master configuration: sets the `cosmo` base theme, links `styles.scss`, controls top navigation (`Home`, `DSP Notes`, `Plugins`), and injects custom script handlers (like the mobile TOC collapse toggle).
  - *Note:* Changes to `_quarto.yml` require restarting `quarto preview`.
- **[styles.scss](/styles.scss)** — Custom styles covering background textures, navbar styling, content card elevation, and robust mobile/tablet media queries (`@media (max-width: 991.98px)`).
- **[index.qmd](/index.qmd)** — Homepage manifesto and landing page.
- **[blog.qmd](/blog.qmd)** — Auto-updating listing page pulling content from `posts/`.
- **[plugins.qmd](/plugins.qmd)** — Showcase page for DSP / VST plugins.
- **[posts/](/posts/)** — Directory for blog posts and Jupyter notebooks (`.qmd` or `.ipynb`).
  - *Requirement:* Every post needs valid YAML front matter (`title`, `date`, `categories`) and **must have a blank line before any `#` headings**.
- **[_DEV_NOTES.md](</_DEV_NOTES.md>)** — Human-readable developer notes.
- **[.github/workflows/publish.yml](</.github/workflows/publish.yml>)** — GitHub Actions automation that builds and publishes the site to GitHub Pages on push.

---

## 3. Recent Features & Mobile UX Additions
- **Mobile & Tablet Responsive Layout (`styles.scss`):**
  - **Symmetrical Wave Candy Navbar:** Slimmer height, centered brand title, and balanced padding on mobile viewports.
  - **Balanced Wood Borders:** Overrides Quarto's default asymmetrical mobile grid spacing with clean, symmetrical wood margins on both sides.
- **Tap-to-Expand "On this page" TOC Drawer (`_quarto.yml` + `styles.scss`):**
  - On screens `<= 991.98px`, the ToC sidebar transforms into a slim, sticky floating glass drawer header with a dropdown arrow (`▾`).
  - Clicking the header toggles the `.toc-open` class via vanilla JavaScript, revealing the list of headings without cluttering small screens.

---

## 4. Common Development Tasks & Commands
- **Local Preview:** Run `quarto preview` in the terminal (stop with `Ctrl + C`).
- **Deployment:** Push changes to `main` via Git; GitHub Actions automatically builds and deploys.
- **File & Formatting Conventions:**
  - Keep styling consistent with the studio-desk skeuomorphic aesthetic.
  - Always make precise, surgical changes. Avoid breaking Quarto markdown conventions.
