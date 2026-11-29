# Sabari B · Video Editor

Portfolio site for Sabari B, video editor for Reels and Shorts.

It's a plain static site (one `index.html` plus `media/`), with no build step.

## Deploy on Vercel

1. Import this repo at vercel.com/new.
2. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
3. Deploy.

If the site ends up on a domain other than `sabarieditz.vercel.app`, update the `og:url` and `og:image` tags in `index.html` so link previews on WhatsApp and Instagram show the right image.

## Files

- `index.html`: the whole site (styles and scripts inline; GSAP, ScrollTrigger and Lenis load from CDNs).
- `media/*.mp4`: the three edits (H.264, 1080×1920).
- `media/*.jpg`, `media/sabari-cutout.webp`: video posters and photos.
- `og.jpg`: link-preview image.
