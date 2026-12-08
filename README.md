# icombe.github.io

Source for Ian Combe's one-page portfolio: https://icombe.github.io/

![Screenshot of the home page in dark mode](docs/screenshot.png)

Plain HTML and CSS. No framework and no build step. The only executable JavaScript is a short inline script: the Save as PDF button, and a scroll to the first matching entry when a skill is clicked. The page works without it.

## Structure

| Path                        | Purpose                                      |
| --------------------------- | -------------------------------------------- |
| `index.html`                | Page content, metadata and structured data   |
| `styles.css`                | Layout, light and dark themes, print styles  |
| `404.html`                  | Not-found page                               |
| `assets/`                   | Headshot, favicon, social image, contour art |
| `robots.txt`, `sitemap.xml` | Crawler files                                |
| `docs/`                     | Editing guide and README screenshot          |
| `.github/`                  | CI workflow and tool configs                 |
| `.editorconfig`             | Editor defaults                              |

## Run locally

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## Quality checks

`.github/workflows/site.yml` runs these on pushes to `main` and `redesign`, and on pull requests to `main`:

- html-validate on both pages
- a lychee link check
- Lighthouse CI, requiring at least 0.95 for performance, accessibility, best practices and SEO

Formatting is checked locally with Prettier:

```bash
npx prettier@3.10.1 --config .github/prettier.json --check "*.{html,css,md}" "docs/*.md" ".github/**/*.{json,yml}"
```

Replace `--check` with `--write` to apply it.

## Deploy

A push to `main` deploys to GitHub Pages, only after the checks pass. The Pages source is set to GitHub Actions.

## License

The code is [MIT licensed](LICENSE). The license does not cover the headshot (`assets/ian-combe.webp`) or the page text, including where they appear in other images: © 2026 Ian Combe, all rights reserved.
