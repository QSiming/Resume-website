# Siming Qi — Resume website

A responsive, accessible static résumé website, based on `Resume-SQ-J.pdf`.

## Files

- `index.html`: résumé content and navigation
- `styles.css`: desktop, mobile, and print layouts
- `script.js`: optional navigation highlighting
- `resume.pdf`: downloadable résumé
- `.nojekyll`: serve the files directly on GitHub Pages

No build tools, dependencies, external fonts, analytics, or API keys are needed.

## Preview locally

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## GitHub Pages

In this repository, open **Settings → Pages** and choose **Deploy from a branch**, the `main` branch, and the `/ (root)` folder. Save, then follow the deployment link shown by GitHub.

## Update

Edit the HTML to change content, and replace `resume.pdf` when the downloadable résumé changes. Commit and push; GitHub Pages republishes the site.
