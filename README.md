# JuCoin Mirror

This repository contains a static mirror of [idnjucoin.com](https://www.idnjucoin.com) captured on 2025‑11‑21. All of the HTML, JavaScript, CSS, and media assets that the landing page loads have been downloaded into the project so the site can run fully offline (except for the mobile redirect, which still points to `https://www.uskux.com/` as in the original page).

## Project Structure

- `index.html`: original landing page markup with relative paths pointing at the mirrored assets.
- `css/`, `js/`, `svg/`, `charting_library/`, `cdn/`: asset directories identical to the production site.
- `favicon.ico`: site icon mirrored from the source.

## Local Preview

You can use any static HTTP server. The simplest option with Node.js installed is:

```bash
npx serve .
```

Then open the printed URL (default `http://localhost:3000`) to verify everything works.

## Deploying

### GitHub Pages

1. Create a new GitHub repository and push this folder's contents.
2. In the repository settings, enable GitHub Pages and point it to the `main` branch (root).
3. After Pages builds, your clone will be accessible at `https://<username>.github.io/<repo>/`.

### Vercel

1. Run `vercel login` locally if you have not already.
2. From the project root, run `vercel` once to set up the project (select “Other” + root directory, no build command, output directory `.`).
3. Run `vercel --prod` to deploy the static mirror.

Vercel automatically detects plain static sites (projects with an `index.html` and asset folders) and serves them without a build step.

## Notes

- The `cdn/iconfont/avue/iconfont.css` file was not available via HTTP when the mirror was taken, so a stub file is included to avoid 404s. If you gain access to the original stylesheet later, replace the stub with the real file.
- The JavaScript bundles in `js/` remain untouched; any future API calls they make will still target the original endpoints configured inside those bundles.


