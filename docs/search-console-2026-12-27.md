# Search Console review — 2026-12-27

Export: Performance on Search, web, last 3 months (data 2026-10-11 to 2026-12-26).

## Totals

| Metric | Value |
| --- | --- |
| Impressions | ~6,000 (pages) / 3,177 attributed to 627 queries |
| Clicks | 22 |
| Devices | Desktop 3,916 impressions (pos 30.5, 6 clicks); mobile 2,050 (pos 30.6, 16 clicks) |
| Top countries | US 3,113 impressions; UK 421; Canada 204 |

## Top pages

| Page | Impr. | Clicks | Avg pos |
| --- | --- | --- | --- |
| /hypochlorous-acid-spray-guide | 1,802 | 0 | 23.8 |
| /at-home-ultrasonic-skin-devices | 847 | 15 | 23.9 |
| /how-to-build-a-simple-morning-skincare-routine | 746 | 0 | 61.0 |
| /scent-stacking-fragrance-layering | 487 | 1 | 12.8 |
| /skincare-fridge-worth-it | 338 | 1 | 16.8 |
| /retinol-and-vitamin-c-together | 297 | 0 | 89.9 |
| /cool-blue-eyeshadow-trend | 290 | 1 | 10.8 |
| /microcurrent-facial-devices-explained | 150 | 0 | 9.8 |

## Query clusters and the articles written for them

| Cluster (impressions) | Gap | New article (go-live date) |
| --- | --- | --- |
| Hypochlorous acid (978) | Condition-specific queries: seborrheic dermatitis, scalp, eczema, rosacea, contact dermatitis, psoriasis, concentration, pregnancy | hypochlorous-acid-for-seborrheic-dermatitis (Dec 28), hypochlorous-acid-for-eczema-and-rosacea (Dec 29), hypochlorous-acid-concentration-and-safety (Dec 30) |
| Skincare fridge / storage (~100) | "what skincare should be refrigerated", "storing skincare" | which-skincare-products-should-be-refrigerated (Dec 28) |
| Straighteners (77) | Plate materials, safety features, heat damage | ceramic-vs-titanium-flat-iron (Dec 28), how-to-prevent-heat-damage-hair (Jan 1) |
| Gua sha vs roller (69) | How-to intent | how-to-use-gua-sha (Dec 29) |
| Fragrance (188) | Longevity, clashes, body mist vs EDT | how-to-make-perfume-last-longer (Dec 29) |
| Morning routine (578, pos 60–85) | Competitive; added the night counterpart instead of another morning page | simple-night-skincare-routine (Dec 30) |
| Blue eyeshadow (107, pos 10–20) | "what makeup looks best on blue eyes" | eyeshadow-for-blue-eyes (Dec 30) |
| Retinol + vitamin C (293, pos 90) | Beginner intent | how-to-start-retinol (Dec 31) |
| Travel / TSA (27) | Travel bottles | travel-skincare-bottles-guide (Dec 31) |
| Ultrasound devices (239) | Scrubber vs ultrasound vs HIFU confusion | ultrasonic-scrubber-vs-ultrasound-device (Dec 31) |
| LED / red light | How-to intent | how-to-use-red-light-therapy-wand (Jan 1) |
| Under-eye patches (22) | "what do under eye patches do" | how-to-use-under-eye-patches (Jan 1) |

## Production issue found

The 14 articles scheduled for Oct 20–22 are listed in the live sitemap but return **HTTP 500**, so none appear in this export. Every on-demand render of the `[slug]` route fails on the live server, even a nonexistent slug that should return 404. Pre-rendered pages, `/search`, `/og/*` and the sitemap work. It could not be reproduced locally (read-only cache, missing runtime env vars and the same build all return 200/404 correctly). Next steps: check the Hostinger runtime logs and Node.js version, and redeploy. A fresh build pre-renders every article whose date has passed, which fixes these 14 regardless of the cause.

## Also done

- Redirects for leftover WordPress URLs seen in this export: /casual-hairstyle, /summer-vibes, /manicure-ideas, /autumn-vibes → /blog.
- All 33 generated images upgraded to full resolution (2000px).
