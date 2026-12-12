# RWA Study

Original static learning portal for GitHub Pages. This repository intentionally does not republish third-party bundles, captured sessions, private API data, or media from the supplied research archive.

## Publish
1. In repository Settings → Pages, choose **GitHub Actions** as the source.
2. The workflow deploys the repository root to GitHub Pages.
3. Expected URL: https://mythbrothers.github.io/Myth-Study-RRwa/

## Add authorized content
Edit `data/catalog.json` and commit. Example:

```json
{"items":[{"title":"Sample lesson","category":"General","description":"Authorized sample","type":"video","url":"https://your-authorized-host/video.m3u8"}]}
```

Supported types: `video` (direct HLS/MP4) and `pdf` (public/authorized PDF URL). HLS requires browser CORS permission. DRM requires the provider's official licensed player. GitHub Pages is static hosting, not a proxy or database.

## Automated sync
Add repository Actions secret `RWA_CONTENT_FEED_URL` pointing to an authorized HTTPS JSON feed with an `items` array. The scheduled workflow validates and commits the catalogue. Without this secret it safely skips.
