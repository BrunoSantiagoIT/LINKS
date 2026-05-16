# Bruno Santiago IT — Link Page

Matrix-style link aggregator page for Bruno Santiago IT Telegram presence.

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g. `brunolink`)
2. Push this folder to the repo:
   ```bash
   git init
   git add .
   git commit -m "init"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/brunolink.git
   git push -u origin main
   ```
3. Go to **Settings → Pages → Source → Deploy from branch → main / (root)**
4. Your site will be live at `https://YOUR_USERNAME.github.io/brunolink/`

## Update links later

Open `index.html` and find the `coming-soon` blocks. Replace `<div class="coming-soon">` with `<a href="YOUR_LINK" target="_blank" rel="noopener">` and close with `</a>` to activate a link.
