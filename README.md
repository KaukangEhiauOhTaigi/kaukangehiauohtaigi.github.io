# 狗公會曉學台語

Source for <https://oh.taigi.info/>, a site for learning Taigi (Learn How to
Learn Taigi in 9 Days!). It is a [Hugo](https://gohugo.io/) site using the
[Docsy](https://www.docsy.dev/) theme, deployed to GitHub Pages.

## Requirements

- [Node.js](https://nodejs.org/) 24 (22 or later works)
- [Go](https://go.dev/), used by Hugo to download the Docsy theme module
- Git

Hugo (extended) and Dart Sass are installed by npm, so run Hugo through the npm
scripts rather than a globally installed `hugo`.

## Working on the site

```bash
npm install              # first time, or after dependency changes
npm run serve            # local preview at http://localhost:1313
npm run build:production # production build into public/
npm run check:links      # build, then check links
```

Content lives in `content/zh-tw/`. Site settings are in `hugo.toml`, style
overrides in `assets/scss/`, and template overrides in `layouts/`.

## Updating the theme

```bash
npm run update:docsy
```

Before a larger jump, read the Docsy release notes: each release lists the Hugo
and Dart Sass versions it is tested with, and `hugo-extended` and
`sass-embedded` in `package.json` should be pinned to those.

## Deployment

Pushing to `main` runs `.github/workflows/deploy-github-pages.yml`, which builds
the site and publishes it to the `gh-pages` branch. Pull requests are built but
not deployed.

## Licence

- **Content** (`content/`, `static/images/`): all rights reserved, for
  non-profit learning use only. See [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
- **Site code and configuration**: Apache License 2.0. See [LICENSE](LICENSE).

Author: Ngô͘ Hê-bí.
