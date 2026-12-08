# Anran Yin — Marketing Portfolio

Static personal portfolio site (plain HTML/CSS/JS, no build step).

## Structure
- `index.html` — home: headline, highlights, skills, selected work, about, contact
- `projects/` — 5 case studies (Context → Role → Goal → Audience → Strategy → Execution → Results → Takeaways)
- `assets/css/style.css` — all styles (brand colors at the top in `:root`)
- `assets/js/main.js` — menu, image zoom, scroll effects. **Set your LinkedIn URL at the top of this file.**
- `assets/Anran-Yin-Resume.pdf` — downloadable résumé (replace this file to update it)

## Preview locally
```
python3 -m http.server 8080
```
Then open http://localhost:8080

## Publish free on GitHub Pages
1. Create a public repo named `<your-github-username>.github.io` (or any name).
2. Upload everything in this folder (or `git push`).
3. Repo → Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save.
4. Your site will be live at `https://<your-github-username>.github.io/` in ~1 minute.
