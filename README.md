# Berlin Links

This folder is configured as a static site for GitHub Pages.

## Publish on GitHub Pages

1. Push this repository to GitHub.
2. Open the repository settings and go to Pages.
3. Select the GitHub Actions deployment source.
4. The workflow in [.github/workflows/deploy-pages.yml](.github/workflows/deploy-pages.yml) will publish the site automatically on pushes to the main branch.

## Files

- [index.html](index.html) — homepage entry point
- [styles.css](styles.css) — site styling
- [script.js](script.js) — small enhancement script
- [.nojekyll](.nojekyll) — prevents Jekyll processing
