# Elton Liang Engineering Portfolio

This folder is ready for **GitHub Pages**. The site consists of one `index.html` containing all four portfolio sections and the supporting compressed reflection video `reflection-video.mp4`.

## Publish to GitHub Pages

1. On GitHub, create a **new repository**, e.g. `engineering-portfolio`. Make it **Public** if you want the site to be accessible without signing in.
2. In the repository, choose **Add file > Upload files** and upload `index.html`, `reflection-video.mp4`, and `.nojekyll` from this folder. Keep the HTML and MP4 **in the root**, not inside an extra folder. You can also upload this README.
3. Commit the changes.
4. Go to **Settings > Pages**. Under **Build and deployment**, select **Deploy from a branch**, branch **main**, folder **/(root)**, then Save.
5. Open the site URL displayed under **Pages**, typically `https://YOUR-USERNAME.github.io/engineering-portfolio/`.

**Important:** GitHub does not publish the ZIP by itself. Unzip it and upload the *contents*. The page must be named `index.html` for automatic loading.

## Notes

- The embedded reflection video is exported as a separate, compressed MP4 (about 4 MB), rather than a data URL inside the HTML, so it loads more efficiently.
- Keep `reflection-video.mp4` alongside `index.html` so the player works.
- The rest of the original website's content, styling, and interactions have been preserved.
- GitHub Pages is public on the web. Check that the portfolio contains only details and media you intend to publish.
