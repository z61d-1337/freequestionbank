# Question Banks - website

Static site for the Standard 10 question banks. No build step, no JavaScript.

```
docs/
  index.html
  style.css
  favicon.svg
  files/        the four question banks as PDFs
```

## Put it on GitHub Pages (free)

1. Create a repository on GitHub (for example `question-banks`).
2. Push this folder to it:
   ```
   git init
   git add .
   git commit -m "Question bank site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/question-banks.git
   git push -u origin main
   ```
3. In the repository: **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
5. Choose branch `main` and folder `/docs`, then **Save**.
6. Wait a minute; the site appears at `https://<your-username>.github.io/question-banks/`.

Tip: if you name the repository `<your-username>.github.io`, the site is served at `https://<your-username>.github.io/` from the root folder instead - in that case move the contents of `docs/` to the repository root and pick `/ (root)` in step 5.

## Editing

- Update the page text in `docs/index.html`.
- Replace a PDF in `docs/files/` with a newer version (keep the same file name).
- Colors and type are set at the top of `docs/style.css`.
