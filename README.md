# gaiaborghi.github.io

Personal research website — plain HTML + CSS, no build step, served by GitHub Pages.

## Publish it (5 minutes)

1. On GitHub, create a **public** repo named exactly `<your-username>.github.io`.
2. Upload `index.html`, `style.css`, `README.md`, the `images/` folder,
   or from a terminal:
   ```bash
   cd site
   git init -b main
   git add .
   git commit -m "Initial site"
   git remote add origin git@github.com:<your-username>/<your-username>.github.io.git
   git push -u origin main
   ```
3. Repo → **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main` / `(root)` → Save.
4. After ~1 minute the site is live at `https://<your-username>.github.io`.

## Edit it

- Search `index.html` for `TODO` — every placeholder is marked.
- Images go in `images/`: `photo.jpg` (portrait, ~4:5), `caos-slam.jpg` and `cr-gs-slam.jpg` (teasers, ~16:10). Missing images show a neutral placeholder.
- Colours and fonts are variables at the top of `style.css`. Dark mode follows the visitor's system setting.
- To add a paper, copy one `<article class="pub">…</article>` block.

## Preview locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
