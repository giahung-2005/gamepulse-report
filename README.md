# GamePulse internship report (Hugo site)

Bilingual (English and Vietnamese) report built from the FCAJ report template with the `hugo-theme-learn` theme.

## Before you publish

1. Set `baseURL` in `config.toml` to your GitHub Pages address.
2. Fill the placeholders in `content/_index*.md`, and sections 1, 3, 4, 6 and 7 (marked with warnings).
3. Add screenshots where pages contain `Screenshot to add` comments, under `static/images/5-Workshop/`.

## Build

```
hugo server
hugo --minify
```

Use Hugo extended 0.134.3 (the version in `.github/workflows`). Pushing to `main` deploys to the `gh-pages` branch.
