# Device Management Strategy Visualization

Interactive HTML visualization of the Device Management product evolution through different phases.

## Hosting on GitHub Pages

### Option 1: Create a separate repository (Recommended)

1. Create a new repository in your enterprise GitHub (e.g., `device-management-strategy`)
2. Push this folder to the new repository:
   ```bash
   git remote add origin git@github.toasttab.com:toasttab/device-management-strategy.git
   git push -u origin main
   ```
3. Go to repository Settings → Pages
4. Under "Source", select the branch (e.g., `main`) and folder (e.g., `/ (root)`)
5. Your site will be available at: `https://toasttab.github.io/device-management-strategy/`

### Option 2: Use existing repository with gh-pages branch

1. Create a `gh-pages` branch:
   ```bash
   git checkout -b gh-pages
   git push -u device-hub-test gh-pages
   ```
2. Go to repository Settings → Pages
3. Under "Source", select `gh-pages` branch
4. Your site will be available at: `https://toasttab.github.io/device-hub-spa/`

### Option 3: Use GitHub Pages with a docs folder

1. Create a `docs` folder and move `index.html` there
2. Go to repository Settings → Pages
3. Under "Source", select `/docs` folder
4. Your site will be available at: `https://toasttab.github.io/device-hub-spa/`

## Local Development

Open `index.html` directly in a browser, or use a local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`

# device-management-test-repo
