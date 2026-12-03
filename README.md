# Page & Quest

A static Amazon-affiliate gift finder for fantasy readers. Plain HTML, CSS, and JS, plus `data/products.json`.

This folder is a local draft. It has not been deployed, and no accounts were created.

## Run it locally

```bash
cd /workspace/giftsite
python3 -m http.server 8080
```

Then open http://127.0.0.1:8080/

## What is already done

- 37 products, each with a verified Amazon ASIN and URL (checked 2026-12-02)
- Filters for budget, recipient, and category
- Five gift guides
- Featured picks for *The Gate of Nyandor*
- Amazon Associates disclosure
- `rss.xml` with an image on every item, for a Pinterest RSS tool
- All Amazon links use one tag value from `js/config.js`

Prices are not shown on the cards. Budget bands reflect live Amazon prices from December 2, 2026. Ratings appear only when a live product page was opened (Book One of *The Gate of Nyandor*).

## Live site

Public URL: https://pbchrist.github.io/pageandquest/

The Amazon Associates tag is `pageandquest-20`, set in `js/config.js`. After changing the tag or `SITE_URL` in `scripts/generate_rss.py`, run `python3 scripts/generate_rss.py`.

Pages is served from the `main` branch root. HTML uses `<base href="/pageandquest/">` so relative paths work on this project-site URL.

Do not invent ASINs, prices, or ratings when you add products. If a field cannot be verified, leave it out.
