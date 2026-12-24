# Nayak Refrigeration

Website for Nayak Refrigeration, an electronics & appliance repair shop in Baripada, Odisha (4.3★ on Google).

A single static page (`index.html`, no build step) with sales/repair info, hours, contact details, and a photo gallery — now using real shop photos from `images/`.

## Updating photos

Real shop photos live in `images/` (`hero.jpg`, `whyus.jpg`, `gallery-shop.jpg`, `gallery-product.jpg`, `gallery-service.jpg`, `contact-shop.jpg`). To swap one out, replace the file with a new photo of the same name (ideally similar aspect ratio — 4:3 for `hero`/`whyus`/`contact-shop`, square for the `gallery-*` ones), commit, and push.

## Deploying

This is a plain static site — no framework, no build step. Point any static host (Vercel, Netlify, GitHub Pages) at this repo and it will serve `index.html` as-is.
