# Sam Osebe – personal website (GitHub Pages + Jekyll)

## What to edit
| What | File |
|---|---|
| Photo | Replace `assets/img/profile.jpg` with your photo (same name, square crop works best) |
| Name, email, LinkedIn, Scholar | `_config.yml` |
| Bio paragraph | `index.md` |
| News | `_data/news.yml` (newest first) |
| Publications | `_data/publications.yml` (newest first; add `link:` or `pdf:` to show links) |
| Awards | `_data/awards.yml` |
| Talks | `_data/talks.yml` |

## Deploy to GitHub Pages
1. On GitHub, create a **public** repository named `<your-username>.github.io`.
2. Upload every file in this folder to the repo root (Add file → Upload files), or:
   ```
   git init && git add . && git commit -m "Personal website"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
3. In the repo go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and Save.
4. After a minute or two the site is live at `https://<your-username>.github.io`.

If you use any other repo name (e.g. `website`), set `baseurl: "/website"` in `_config.yml`; the site will be at `https://<your-username>.github.io/website`.

## Preview locally (optional)
```
bundle install
bundle exec jekyll serve
```
Then open http://localhost:4000.
