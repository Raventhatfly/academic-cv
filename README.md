# Feiyang Wu's personal homepage

Static academic homepage with a biography, contact links and papers.

- Website: https://raventhatfly.github.io/academic-cv/
- Active deployment branch: `v2`
- Previous Hugo version: `main`

Edit `index.html`, update styles in `assets/css/style.css`, and place images or the CV in `assets/`.

To preview locally, run `python3 -m http.server 8765` and open http://localhost:8765/.

Pushing to `v2` runs `.github/workflows/publish.yaml`. The workflow publishes only `index.html`, `.nojekyll` and `assets/` to GitHub Pages, without Hugo or package dependencies. GitHub Pages uses GitHub Actions, and the `github-pages` environment permits deployments from `v2`.
