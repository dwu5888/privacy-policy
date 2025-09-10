
# Privacy Policy Page (GitHub Pages Ready)

This repo contains a bilingual (EN/ZH) privacy policy page you can publish on GitHub Pages.

## Quick publish (no command line)

1. Create a new GitHub repo (e.g., `privacy-policy`).
2. Upload the three files from this folder:
   - `privacy.html`
   - `.nojekyll`
   - `README.md` (optional)
3. Go to **Settings → Pages**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` (or `master`) and `/ (root)`
4. Wait ~1 minute, then open:
   - `https://<your-username>.github.io/privacy-policy/privacy.html`
5. Paste that URL into Google Play Console's **Privacy policy URL** field.

## With Git

```bash
git init
git add privacy.html .nojekyll README.md
git commit -m "Add bilingual privacy policy page"
git branch -M main
git remote add origin https://github.com/<your-username>/privacy-policy.git
git push -u origin main
# Enable GitHub Pages in Settings → Pages → Source: Deploy from a branch
```

## Force a language
Append `?lang=en` or `?lang=zh` to the URL if you need to share a specific language.
