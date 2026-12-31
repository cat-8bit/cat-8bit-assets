# cat-8bit-assets

Static media assets for the website at <https://cat-8bit.us.ci/>.

The website is hosted on Cloudflare Workers. Its Worker proxies `/wallpapers/*`, `/music/*` and `/assets/*` to the files attached to the `site-assets` release of this repository, so the Cloudflare deployment can stay under the 25 MiB per-file static-asset limit while keeping all wallpapers.

Release page: <https://github.com/cat-8bit/cat-8bit-assets/releases/tag/site-assets>

## Asset names

Release assets are flat files. Each source path is flattened by replacing `/` with `__`:

- `wallpapers/azusa/scene.pkg` -> `wallpapers__azusa__scene.pkg`
- `assets/fonts/Quicksand-Bold.otf` -> `assets__fonts__Quicksand-Bold.otf`
- `music/abc.mp3` -> `music__abc.mp3`

Do not edit the Release assets by hand. They are synced from the website source project by its `cloudflare/upload-assets.mjs` script, which skips files whose SHA-256 digest has not changed.