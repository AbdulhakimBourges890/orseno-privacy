# Orseno Privacy Policy

Static privacy policy page for the Orseno Android app, published with GitHub Pages.

- Page: `index.html` (self-contained, no build step)
- Intended URL: https://abdulhakimbourges890.github.io/orseno-privacy/

## Preview locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8080
# http://localhost:8080
```

## Publish (one-time)

1. Create an **empty public** repository named `orseno-privacy` on GitHub
   (no README, no .gitignore).
2. From this folder:

```bash
git init -b main
git add index.html README.md
git commit -m "Add Orseno privacy policy page"
git remote add origin https://github.com/AbdulhakimBourges890/orseno-privacy.git
git push -u origin main
```

3. Enable Pages: repository → **Settings → Pages** →
   **Source: Deploy from a branch** → **Branch: `main`**, folder **`/ (root)`** → Save.
4. The page is live at https://abdulhakimbourges890.github.io/orseno-privacy/
   after the first Pages build (usually under a minute).

With the GitHub CLI instead of steps 1-3:

```bash
gh repo create orseno-privacy --public --source . --push
gh api -X POST repos/AbdulhakimBourges890/orseno-privacy/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

## Before publishing

- Replace the contact email in `index.html` if it should not be the git-configured address.
- Re-read the policy if the app starts collecting anything (analytics, crash reports, cloud sync).
