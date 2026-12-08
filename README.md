# 💍 Wedding Invitation Website Template

A free, elegant, **single-page wedding invitation website** — one plain `index.html` with inline CSS + JavaScript and **no build step**. Open an envelope, play music, scratch to reveal the date, scroll through animated event cards, and let guests get directions and RSVP. Works great as a **digital wedding card / save-the-date** you can share on WhatsApp.

![license](https://img.shields.io/badge/license-MIT-green)
![no build](https://img.shields.io/badge/build-none-blue)
![mobile friendly](https://img.shields.io/badge/mobile-friendly-ff69b4)

**🔗 Live demo → https://digitalhulk.github.io/wedding-invitation-template/**

![Wedding invitation envelope](screenshots/envelope.jpg)

> All names, dates, venues and phone numbers are **dummy sample data** (Salman & Aishwarya, Mumbai). Replace them with the real details before you share.

## ✨ Features

- 💌 **Tap-to-open envelope** intro animation
- 🎵 **Background music** (starts on first tap; royalty-free Canon in D)
- 🪙 **Scratch-to-reveal** save-the-date card
- 🗓️ **Animated event cards** that replay as you scroll (Haldi, Mehendi, Wedding, Reception…)
- 📍 **Google Maps** embeds + one-tap **Get directions**
- 📞 **Call buttons** and a **WhatsApp** credit/booking link
- 📱 **Mobile-first**, responsive, and respects `prefers-reduced-motion`
- ⚡ **Zero dependencies** — no framework, no build, just open the file

## 🖼️ Screenshots

| Invitation | Events |
|---|---|
| ![Hero](screenshots/hero.jpg) | ![Event cards](screenshots/events.jpg) |

👉 **[Open the live demo](https://digitalhulk.github.io/wedding-invitation-template/)**

## 🚀 Quick start

```bash
# clone
git clone https://github.com/digitalhulk/wedding-invitation-template.git
cd wedding-invitation-template

# preview locally (either one)
npm start              # uses: npx serve .
python -m http.server 8000
```

Then open `http://127.0.0.1:8000/`. The music button only appears when `music.mp3` is present next to `index.html`.

## 📝 Customise (everything is in `index.html`)

| What | Where |
|------|-------|
| Names | `<title>`, the `og:` meta tags, the envelope (`#env`), the two `.hero` `<h1>`, the `.medal`, the `.end` heading and the hashtag |
| Parents / family | `.hero .par` lines and the `.box` in the family section |
| Dates & times | the scratch card and each `.card` in `#events` |
| Venues & maps | each `.venue` block: text, the `maps?q=...` iframe and the `maps/dir/?...destination=...` button |
| Phone numbers | the `.tel` links near the bottom |
| Credit / booking | the footer `.credit` — point the `wa.me/` link to your WhatsApp |
| Link preview image | add a 1200×630 `cover.jpg` and fill in the `og:image` meta (there's a comment where it goes) |

## 🖼️ Images & music

This template ships with **no image files** — every background is a pure CSS gradient, so it's fully self-contained and free to reuse. Want photos? Add an `art/` folder and point the `#env` / `.hero` `background`, each card's `--bg` and `section.floral:before` at your files.

`music.mp3` is **"Canon in D Major" by Kevin MacLeod** (incompetech.com), licensed **CC BY 3.0** — keep the footer credit if you keep the track, or drop in your own `music.mp3`.

## 📁 Project structure

```
wedding-invitation-template/
├── index.html      # the whole site (HTML + CSS + JS)
├── music.mp3       # background music (CC BY 3.0)
├── package.json
├── LICENSE
└── README.md
```

## 🌐 Deploy

Any static host works — **Vercel**, **Netlify**, **GitHub Pages**, **Cloudflare Pages** or any shared hosting. Just upload `index.html` and `music.mp3` (plus an `art/` folder only if you add images).

## 📄 License

[MIT](LICENSE) — free for personal and commercial use. The bundled music is CC BY 3.0 (keep its credit). Not affiliated with any real person named in the sample data.
