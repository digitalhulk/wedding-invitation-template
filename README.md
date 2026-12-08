# Wedding Invitation — single-page template

A one-page, mobile-friendly wedding invitation website. One plain `index.html` (inline CSS + JS, no build step). Opens with a tap-to-open envelope, background music, a scratch-to-reveal date card, animated event cards, Google Maps, call buttons and a WhatsApp credit link.

All names, dates, addresses and phone numbers in this repo are **dummy sample data** (Salman & Aishwarya, Mumbai). Replace them with the real details before using.

## Preview locally

```
python -m http.server 8000
```

Then open http://127.0.0.1:8000/ — the music button only appears when `music.mp3` is present next to `index.html`.

## What to change (all in `index.html`)

- **Names** — `<title>`, the `og:` meta tags, the envelope (`#env`), the two `<h1>` in `.hero`, the `.medal`, `.end` heading and `#...` hashtag.
- **Parents / family** — `.hero .par` lines and the `.box` in the family section.
- **Dates & times** — the scratch card and each `.card` in `#events`.
- **Venues & maps** — the `.venue` blocks: text, the `maps.google.com/maps?q=...` iframe and the `maps/dir/?...destination=...` button.
- **Phone numbers** — the `.tel` links near the bottom.
- **Credit** — the footer `.credit`: point the `wa.me/` link to the card maker's WhatsApp number.
- **Link preview image** — add a 1200×630 `cover.jpg` and fill in the `og:image` meta (there's a comment where it goes).

## Images

This template ships with **no image files** — all backgrounds are pure CSS gradients, so it's fully self-contained and free to reuse. To use your own photos instead, add them to an `art/` folder and point the `#env` / `.hero` `background`, each event card's `--bg`, and `section.floral:before` at your files. You can also drop a couple illustration into each card with an `<img class="art" ...>` (the card then shows the picture in place of the big date numeral).

## Music

`music.mp3` is **"Canon in D Major" by Kevin MacLeod** (incompetech.com), licensed under **CC BY 3.0** — keep the credit line in the footer if you keep this track, or swap in your own file named `music.mp3`.

## Deploy

Any static host works (Vercel drop-upload, Netlify, Hostinger File Manager, GitHub Pages). Upload `index.html` and `music.mp3` (plus an `art/` folder only if you add your own images).
