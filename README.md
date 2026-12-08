# Daphne Starina J — Interactive Web Portfolio

Self-contained, zero-dependency interactive portfolio built for [github.com/daphstarina22](https://github.com/daphstarina22).

## Preview Locally

Open `index.html` directly in any browser, or run a local static server:

```bash
cd portfolio
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy to GitHub Pages (`daphstarina22.github.io`)

1. Create a public GitHub repository named **`daphstarina22.github.io`** under your account (`daphstarina22`).
2. Copy the contents of this `portfolio/` folder (`index.html` and `README.md`) into that repository and push to `main`:

```bash
git init
git add index.html README.md
git commit -m "Add interactive engineering portfolio"
git branch -M main
git remote add origin https://github.com/daphstarina22/daphstarina22.github.io.git
git push -u origin main
```

3. In **Settings → Pages**, set **Source** to `Deploy from a branch` (`main` / `/ (root)`). Your portfolio will be live at `https://daphstarina22.github.io`.
