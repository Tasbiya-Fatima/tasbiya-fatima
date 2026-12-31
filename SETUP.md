# Setup guide

## Publish
1. On GitHub, create a **public** repository named exactly `tasbiya-fatima`.
2. Unzip this package. Upload `README.md`, the `assets` folder and `SETUP.md` to the `main` branch (Add file > Upload files).
3. Add the workflow with Add file > Create new file, name it `.github/workflows/snake.yml`, and paste the contents of that file. (`.github` is a hidden folder, so drag-and-drop may skip it.)

## Turn on the snake
1. Repository **Settings > Actions > General > Workflow permissions**: choose **Read and write permissions**, then Save.
2. **Actions** tab > **Generate contribution snake** > **Run workflow**.
3. When the run is green, check that the `output` branch has `github-snake-dark.svg`. Then refresh your profile.

The snake image stays broken until that first successful run.

## Social links
In `README.md`, under "Connect With Me", replace a placeholder `<img ...>` with a linked one:

```html
<a href="https://www.linkedin.com/in/YOUR-ID"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
<a href="mailto:YOUR-EMAIL"><img src="https://img.shields.io/badge/Email-bb9af7?style=for-the-badge" alt="Email"></a>
<a href="https://YOUR-SITE"><img src="https://img.shields.io/badge/Portfolio-7aa2f7?style=for-the-badge" alt="Portfolio"></a>
```

## Add a project
Copy the project template inside the HTML comment under "Featured Projects", paste it outside the comment, and fill in real details. Delete a placeholder image for each project you add.

## Troubleshooting
- **Local images missing:** the folder must be `assets` (all lowercase), next to `README.md`. File names are case-sensitive.
- **Stats or top languages broken:** the public `github-readme-stats` instance is often rate-limited or paused (503). Deploy your own copy from https://github.com/anuraghazra/github-readme-stats to Vercel, then replace `github-readme-stats.vercel.app` in both URLs with your domain.
- **Streak or activity graph missing:** wait and refresh; these are third-party services.
- **Old image still showing:** GitHub caches images. Hard refresh, or wait a while.
- **Snake missing:** check the workflow log, the write permission and the `output` branch.
