# icombe.github.io

Source for Ian Combe's one-page portfolio: https://icombe.github.io/

Plain HTML and CSS. No framework and no build step. The only executable JavaScript is a short inline script for the Save as PDF button.

## Structure

| Path                        | Purpose                                     |
| --------------------------- | ------------------------------------------- |
| `index.html`                | Page content, metadata and structured data  |
| `styles.css`                | Layout, light and dark themes, print styles |
| `404.html`                  | Not-found page                              |
| `assets/`                   | Headshot, favicon and social preview image  |
| `robots.txt`, `sitemap.xml` | Crawler files                               |
| `docs/editing.md`           | How to edit the page                        |
| `.github/`                  | Quality checks and deployment               |

## Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## Quality checks and deployment

`.github/workflows/site.yml` runs html-validate, a lychee link check and Lighthouse CI on pushes to `main` and `redesign`, and on pull requests to `main`. Lighthouse requires at least 0.95 for performance, accessibility, best practices and SEO.

A push to `main` deploys to GitHub Pages only after those checks pass.
