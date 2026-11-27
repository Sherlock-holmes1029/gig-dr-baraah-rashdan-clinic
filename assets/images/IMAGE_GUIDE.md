# Dr. Bara’ah Rashdan Clinic (`clinic-master`) — Image Asset Guide

Place your real clinic photography downloaded from **[@dr.baraahrashdan](https://www.instagram.com/dr.baraahrashdan/)** into this `assets/images/` directory using the **exact filenames** listed below before deploying.

Until local photos are placed here, `index.html` automatically falls back to curated, high-resolution Unsplash dermatology & aesthetic clinic photography (and a bespoke `BR` deep-slate & dusty-rose serif SVG monogram for the clinic logo) so the site renders 100% finished immediately.

## Required Filenames & Recommended Dimensions

| Filename | Where It Appears | Recommended Aspect / Resolution | Notes |
| --- | --- | --- | --- |
| `logo.png` | Sticky header & footer brand mark | Square `1:1` transparent PNG, min `400×400px` | Automatically falls back to the bespoke `BR` (`#262930` / `#C0847E`) serif monogram SVG badge if not yet placed. |
| `doctor-portrait.jpg` | Editorial Hero showcase card | Portrait `4:5` or `3:4`, min `1200×1500px` | High-resolution portrait of Dr. Bara’ah Rashdan or signature clinic hero photo from `@dr.baraahrashdan`. |
| `clinic-interior.jpg` | About & Clinic Standards section | Landscape `4:3` or `16:10`, min `1400×1050px` | Clean, bright interior shot showcasing the Abdoun clinic suite on Amirah St. and medical hygiene standards. |

## Optimization & Deployment Checklist

1. **Compress before uploading:** Export `.jpg` files as progressive JPEG (or WebP referenced in `CLINIC_CONFIG.images`) under **350 KB** for instant loading on mobile 4G networks.
2. **Keep filenames exact:** Match lowercase filenames (`logo.png`, `doctor-portrait.jpg`, `clinic-interior.jpg`) because Netlify and Cloudflare Pages run on case-sensitive Linux servers.
3. **Production Launch SEO Note:** `<meta name="robots" content="noindex, nofollow" />` is active for staging previews. Switch it to `index, follow` when connecting the live production domain.
4. **Instant zero-build deployment:** Drag and drop the `dr-baraah-rashdan/` folder directly into **Netlify Drop** (`app.netlify.com/drop`) or connect it to **Cloudflare Pages** with no build command and output directory set to `/`.
