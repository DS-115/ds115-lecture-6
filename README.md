# DS 115 — Lecture 6: Where Can Data Science Take Me?

Lecture 6 of 6 (final lecture) in **DS 115: Exploring Data Science**.

- **Course home (site):** https://DS-115.github.io/ds115/
- **This site (once published):** https://DS-115.github.io/ds115-lecture-6/

## What's in this repository

- `index.qmd` — landing page for the lecture.
- `slides/day6.qmd` — the lecture slides (Quarto / Reveal.js); `slides/day6.css` adds Day-6-specific styles.
- `reflection.qmd` — the final reflection page (a separate Canvas assignment).
- `resources.qmd` — sources and further reading.
- `teaching-guide.md` — class timing and facilitation notes.
- `survey/` — Google Forms setup guide and copy-and-paste text for the course feedback survey.
- `assets/site.css`, `assets/survey-qr.png` — site styling and the survey QR code used in the slides.
- `scripts/render.py` — helper that builds with Quarto when available (fallback build is no longer needed).
- `README-original.md` — the original package notes for this lecture.
- `theme.scss` and `slides/_metadata.yml` — the shared DS 115 slide theme and deck defaults.

## View it locally

Install [Quarto](https://quarto.org), then from this directory:

```sh
quarto render
```

Open `docs/index.html` in a browser, or use `quarto preview` to watch changes.

## How it's published

The GitHub Actions workflow in `.github/workflows/quarto-github.yml` renders the site on every push to `main` and deploys the output to the `gh-pages` branch. In the repository's GitHub Pages settings, choose **Deploy from a branch** → `gh-pages` → `/`.

## Course navigation

- [DS 115 course home](https://DS-115.github.io/ds115/)
- Previous: [Lecture 5 — Building Your BYU Experience](https://DS-115.github.io/ds115-lecture-5/)
