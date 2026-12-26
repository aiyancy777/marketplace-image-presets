# Marketplace Product Image Export Presets

11 ready-made export presets (canvas size, background, format, quality, product fill) for product photos — the same presets used by [CheckMainImage](https://checkmainimage.com/tools/preset), which renders them **locally in the browser**.

Presets are computed from the 2026 marketplace specs; see [main-image-requirements-2026](https://github.com/) style table at <https://checkmainimage.com/rules>.

## Presets

| Preset | Size | Background | Format | Quality | Target fill |
|---|---|---|---|---|---|
| Amazon Main Image | 2000×2000 | #ffffff | JPEG | 0.92 | 0.85 |
| eBay Listing | 1600×1600 | #ffffff | JPEG | 0.9 | 0.85 |
| Shopify Product | 2048×2048 | #ffffff | JPEG | 0.9 | 0.88 |
| Etsy Listing | 2000×2000 | #ffffff | JPEG | 0.9 | 0.85 |
| Walmart Marketplace | 2000×2000 | #ffffff | JPEG | 0.92 | 0.85 |
| Instagram Square | 1080×1080 | #ffffff | JPEG | 0.9 | 0.9 |
| TikTok Shop | 1080×1080 | #ffffff | JPEG | 0.9 | 0.85 |
| Shopee Listing | 1024×1024 | #ffffff | JPEG | 0.9 | 0.85 |
| Temu Main Image | 1600×1600 | #ffffff | JPEG | 0.9 | 0.85 |
| Temu Apparel 3:4 | 1340×1785 | #ffffff | JPEG | 0.9 | 0.85 |
| AliExpress Main Image | 1000×1000 | #ffffff | JPEG | 0.9 | 0.85 |

## Files

- [`presets.csv`](./presets.csv) · [`presets.json`](./presets.json) — machine-readable copies.

## Notes

- Presets are export targets, not compliance guarantees: for Amazon the 2000×2000 square with pure white RGB 255,255,255 and ~85% fill is the recommended combination.
- TikTok Shop / Shopee / Temu / AliExpress canvas sizes follow each platform's minimum or documented recommendation; check `<https://checkmainimage.com/rules>` for the sourced table.

## Try them without code

<https://checkmainimage.com/tools/preset> — drop a photo, pick a preset, export. Nothing is uploaded.

## License

CC BY 4.0 — reuse with attribution and a link to <https://checkmainimage.com/>.
