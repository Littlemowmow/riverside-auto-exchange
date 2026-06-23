# Riverside Auto Exchange

Mobile-first marketing website for **Riverside Auto Exchange** — an independent
dealer who personally buys and sells quality used cars (not a big-lot
dealership). Two clear calls to action: *sell us your car* and *browse inventory*.

## What's here
- `index.html` — the entire site. One self-contained file: no build step, no
  external JavaScript, no image dependencies (cars and icons are inline SVG/CSS).
  The only external request is Google Fonts.

## Run it
Open `index.html` in any browser, or serve the folder:
```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploy ($0)
Works on any static host — GitHub Pages, Netlify, Cloudflare Pages, Vercel.
For GitHub Pages: Settings → Pages → deploy from the `main` branch root.

## Before going live
Phone, email and hours are **placeholders** — search the file for
`(313) 555-0173`, `deals@riversideautoexchange.example` and the hours block and
replace them. The "instant offer" form is a visual mock-up (no backend yet), and
the inventory cards use sample vehicles — swap in real listings, prices and
photos when ready.

## Features
- Sticky nav with mobile slide-out drawer menu
- Instant cash-offer estimator panel (visual mock-up) + curated inventory grid
- Sections: hero, sell/buy paths, inventory, why-me, reviews, contact
- Accessible: semantic landmarks, focus styles, ARIA labels
