# Vesak Card Generator — Deploying to GitHub Pages

This repository contains a static Vesak greeting card generator (HTML/CSS/JS). Below are simple steps to publish it to GitHub Pages and verify the site.

## Quick publish (recommended)

1. Create a GitHub repository (via web UI) named e.g. `vesak-card-generator`.
2. From your project folder, run:

```bash
git init
git add .
git commit -m "Initial commit: Vesak Card Generator"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

3. This repository includes a GitHub Actions workflow that will automatically publish the repository root to GitHub Pages when you push to `main`.

4. After the first successful push, open: `https://<your-username>.github.io/<repo-name>/` (it can take a minute to become available).

## Manual Pages setup (alternative)

- In your repository on GitHub, go to **Settings → Pages** and set the Source to `main` branch and `/ (root)`; save. GitHub will publish your site from the repository root.

## Local testing

Run a quick static server to test locally:

```bash
# Python 3
python -m http.server 8080
# then open http://localhost:8080
```

## Notes
- The included GitHub Actions workflow (`.github/workflows/deploy-pages.yml`) uploads the repository content as the Pages artifact and triggers GitHub Pages to publish it. No build step is necessary for this static site.
- If you want to use a custom domain, add a `CNAME` file with the domain name and configure DNS to point at GitHub Pages.

If you want, I can create the repo and push these files for you — I will need the Git remote URL or your permission to use your GitHub account (I cannot push without credentials). Otherwise follow the steps above and I can help verify the deployment.