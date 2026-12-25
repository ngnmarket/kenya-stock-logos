# Kenya Stock Logos

Logos of companies and funds listed on the Nairobi Securities Exchange (NSE), named by ticker.

| Format | Size | Directory |
| --- | --- | --- |
| PNG | 128×128px | `dist/png/` |
| WebP | 128×128px | `dist/webp/` |
| ICO | 16×16, 32×32 and 48×48px | `dist/ico/` |

Each logo sits on a white square without stretching or cropping. White artwork gets a dark square instead.

## Use from a CDN

```text
https://cdn.jsdelivr.net/npm/kenya-stock-logos@1/dist/png/SCOM.png
https://cdn.jsdelivr.net/npm/kenya-stock-logos@1/dist/webp/EQTY.webp
```

## Install

```bash
npm install kenya-stock-logos
```

```js
const { getLogoPath, getLogoUrl, hasLogo, listSymbols } = require("kenya-stock-logos");

getLogoPath("SCOM", "png");
getLogoUrl("EQTY", "webp");
hasLogo("KCB");
listSymbols();
```

## Command line

```bash
npx kenya-stock-logos list
npx kenya-stock-logos copy --symbols=SCOM,EQTY --formats=png,webp --dest=./public/logos
```

## Add or update a logo

1. Put the best official image in `logos/TICKER.png` (SVG, JPEG and WebP also work). This folder is not committed.
2. Add the ticker to `sources.json` with a link to the official page it came from. Add `"tile": "dark"` for white artwork.
3. Run `npm run process`, then `npm run validate`.
4. Commit `dist/` and `sources.json`.

## License and trademarks

The code is MIT licensed. Logos and trademarks belong to their owners, and including them here does not imply affiliation or endorsement.
