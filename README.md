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

`art/` holds the floral backgrounds and the couple illustrations used on the event cards. Replace them with your own artwork of the same names, or point the `src` / `url(...)` references at new files. Each couple image retries once and then hides itself if it fails to load, so a missing one never breaks the layout.

## Music

`music.mp3` is **"Canon in D Major" by Kevin MacLeod** (incompetech.com), licensed under **CC BY 3.0** — keep the credit line in the footer if you keep this track, or swap in your own file named `music.mp3`.

## Deploy

Any static host works (Vercel drop-upload, Netlify, Hostinger File Manager, GitHub Pages). Upload `index.html`, `music.mp3` and the `art/` folder.
