# GitHub Pages deployment

The [repository](https://github.com/idavidkhan/DevOps) publishes the portfolio at [https://idavidkhan.github.io/DevOps/](https://idavidkhan.github.io/DevOps/). Paths are case-sensitive. Keep `/DevOps/` in the built asset URLs and the absolute sharing URLs.

## Publish the site

1. In the repository, open **Settings > Pages** and select **GitHub Actions** as the source.
2. Run `npm ci`, `npm run lint` and `npm run build` locally. Use `npm run preview` to inspect the result.
3. Push the reviewed change to `main` or start **Deploy to GitHub Pages** manually from **Actions**.
4. Check the build and deploy jobs, then open the published page in a fresh browser tab.

The [workflow](../.github/workflows/deploy.yml) uses Node.js 22. It installs the locked dependencies, runs Oxlint, builds the site and uploads `dist/`. The deployment job publishes the uploaded artifact. A newer run in the Pages concurrency group cancels an in-progress run.

The archive includes a prebuilt copy for inspection. Git ignores `dist/`, and the workflow generates a fresh copy from source. Keep permanent updates in the root HTML and [public directory](../public).

## Search and sharing

The [HTML head](../index.html) contains the canonical address, Open Graph profile tags, a large X card and structured data. These values are available to a sharing service before React loads.

| Resource                                                                 | Expected result                                                                                 |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| [Canonical page](https://idavidkhan.github.io/DevOps/)                   | The canonical link, Open Graph URL and structured page URL match, including the trailing slash. |
| [Social preview](https://idavidkhan.github.io/DevOps/social-preview.jpg) | The image is a 2400 × 1260 JPEG. Both card formats and the structured page image reference it.  |
| [Sitemap](https://idavidkhan.github.io/DevOps/sitemap.xml)               | The single page appears once. Section fragments stay within the document.                       |
| [Manifest](https://idavidkhan.github.io/DevOps/site.webmanifest)         | The icon paths resolve to the 192-pixel and 512-pixel files in the favicon directory.           |

The [project robots file](../public/robots.txt) lists the sitemap. Host-wide crawler rules belong at the origin root. A file under `/DevOps/` does not control other sites on the same host.

## Update an image

For links to the website, replace [social-preview.jpg](../public/social-preview.jpg). Check the image address, alternative text, media type and dimensions in the HTML head. Rebuild and open the published image directly. A sharing service may retain an earlier card in its cache.

For links to the repository, upload the 1280 × 640 PNG in **Settings > General > Social preview**. GitHub stores that choice separately. The 1000 × 658 WebP is intended for a project gallery.

## Move the portfolio

If the repository name or host changes, update the base in [vite.config.ts](../vite.config.ts), the favicon and manifest paths, and all absolute page and image URLs in [index.html](../index.html). Update the [sitemap](../public/sitemap.xml), robots file and documentation links together. Rebuild and verify that JavaScript, CSS, icons and the social image load under the new address.

[Development](DEVELOPMENT.md) · [Content management](CONTENT_MANAGEMENT.md) · [Support](../SUPPORT.md)
