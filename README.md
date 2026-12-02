# Kkkonrad_PageSpeed

Serves every JPEG/PNG from `pub/media` as WebP on storefront pages — product
images, category images and CMS images — with no configuration and no change to
templates. It does only what Hyvä does not already do for page speed.

Measured on the demo store (mobile): home page images **953 → 456 KB**, category page
**297 → 164 KB**.

## Features

- Rewrites media URLs in the rendered HTML (plain and JSON-escaped) to `<file>.webp`
  before the full page cache stores the page, so cached pages are WebP too
- Converts on demand: the first page that needs an image writes `a/b.jpg.webp` next to
  the original (GD, quality 80)
- Never makes things worse: a WebP larger than the original is not used
- Refreshes the copy when the original is newer; flushing the catalog image cache deletes
  the copies with the originals

## Requirements

- Magento 2.4, PHP 8.1+ with GD compiled with WebP support (`php -r 'var_dump(gd_info()["WebP Support"]);'`)
- Any theme

## Installation

```bash
git clone https://github.com/kkraszy/magento-2-page-speed-webp.git app/code/Kkkonrad/PageSpeed
bin/magento module:enable Kkkonrad_PageSpeed
bin/magento setup:upgrade
bin/magento cache:flush
```

## How to use

Nothing to configure. After installing:

1. Open any page twice (the first visit creates the WebP copies).
2. Check the result in the browser's DevTools → Network → Img: image URLs end in
   `.jpg.webp` / `.png.webp` and the *Type* column says `webp`.
3. Or from the shell:
   ```bash
   curl -s https://your-shop.example/ | grep -o 'media/[^"]*\.webp' | head
   find pub/media -name '*.webp' | wc -l
   ```

Turn it off with `bin/magento module:disable Kkkonrad_PageSpeed` and flush the cache;
the original URLs come back.

## How it works

- A plugin on `Controller\ResultInterface::renderResult` (`sortOrder -10`, before the full
  page cache stores the page) rewrites media URLs in the HTML.
- **Only the URL changes.** No `<picture>`: Hyvä's product cards and gallery swap `src`
  from Alpine, and a `<source>` would override that.
- **Skipped:** a file that is missing at render time (it will be resized later), a WebP that
  comes out larger than the original, and anything past 2 s of conversion in one request.
  Those stay JPEG/PNG until the page is next rendered.

## Limitations

- Browsers without WebP (Safari < 14) would get broken images.
- Not included, because Hyvä already does it: JS/CSS merging, bundling, minification,
  deferred JS, lazy loading.
- Not included at all: AVIF (GD encodes it too slowly to do inline), responsive `srcset` for
  CMS images, delayed third-party scripts, critical CSS.
