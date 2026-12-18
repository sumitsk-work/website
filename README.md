# Sumit Kumar — academic website

This repository contains the source for the personal academic website, built with Jekyll and GitHub Pages.

## Local preview
Install Ruby and Bundler, then run:

```bash
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000/website/.

## Deployment
The GitHub Actions workflow in `.github/workflows/pages.yml` builds the Jekyll site and deploys it to GitHub Pages. In the repository settings, ensure **Settings → Pages → Build and deployment → Source** is set to **GitHub Actions**.

## Editing content
- Update `index.md`, `research.md`, `about.md`, and other top-level Markdown pages.
- Add verified publication entries under `_publications/`.
- Add project pages under `_projects/`.
- Replace the CV placeholder with a link to a PDF once supplied.

Content is intentionally conservative: no publication metadata, awards, or contact details have been invented.


Deployment trigger: workflow configuration verified; this commit triggers the Pages build.
