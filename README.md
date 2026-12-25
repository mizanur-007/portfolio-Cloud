# Md. Mizanur Rahman — Cloud & DevSecOps Portfolio

This is the complete static website source, including the latest portrait and updated certifications. It does not require Node.js, npm, a database, or a server-side build.

## Preview locally

Open `index.html` in a browser. To use a local HTTP server, run:

```sh
python -m http.server 8000
```

Then visit http://localhost:8000/ .

## Publish with GitHub Pages

1. Create a public repository on GitHub, named `portfolio` or `YOUR-USERNAME.github.io`.
2. Upload all extracted files and the `assets/` directory to the repository root, so `index.html` is at the top level. Commit them to `main`.
3. In the repository, open **Settings > Pages**.
4. Under Build and deployment, choose **Deploy from a branch**. Select `main` and `/ (root)`, then save.
5. Wait for the Pages deployment to finish. The Pages settings will show the live URL.

A repository named `portfolio` is available at `https://YOUR-USERNAME.github.io/portfolio/`. A repository named exactly `YOUR-USERNAME.github.io` is available at `https://YOUR-USERNAME.github.io/`.

The site intentionally uses relative file paths so either URL structure works. The empty `.nojekyll` file tells GitHub Pages to serve the site without Jekyll processing.

## Files

- `index.html` — main portfolio
- `styles.css` — responsive styling
- `script.js` — navigation and project filters
- `resume.html` — printable résumé
- `assets/mizanur-rahman.webp` — original supplied portrait

You can modify these files and commit your changes to the configured branch to update the published portfolio. Review your public contact details and photograph before making the repository or website public.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
