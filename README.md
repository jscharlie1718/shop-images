# shop-images (public)

Product images for the three shops, served via GitHub Pages.
The shop database stores only relative paths such as
`dessert/ds-001-01.webp`; the FastAPI app prepends IMAGE_BASE_URL
(`https://<github-user>.github.io/shop-images/images`).

## Layout
- images/dessert/   luxury patisserie
- images/drink/     hand-shaken drink shop
- images/retro/     nostalgic toys & snacks
- images/banners/   hero banners / logos

## Rules
- WebP only, longest side <= 1600px, target <= 200KB per product image.
  (GitHub Pages: published site <= 1GB, ~100GB/month soft bandwidth.)
- File name = SKU + sequence, lowercase: `ds-001-01.webp`
- Never put customer/order data here; this repo is public.

## Enable GitHub Pages
Repo Settings -> Pages -> Source: Deploy from a branch -> main / (root).
