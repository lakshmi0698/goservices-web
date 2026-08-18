# GoServices — Home Cleaning Website

A single-file, self-contained website (Tailwind CDN + vanilla JS) for GoServices,
a Bengaluru home-cleaning brand. No build step required.

## Quick start

Just open `index.html` in a browser — everything (styles, fonts via Google Fonts CDN,
icons as inline SVG) is in one file.

## Push to GitHub

```bash
git init
git add .
git commit -m "GoServices site"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

## Deploy to a clean *.pages.dev subdomain (Cloudflare Pages)

1. Go to https://dash.cloudflare.com → **Workers & Pages** → **Create** → **Pages** → **Connect to Git** (or **Upload assets** if you don't want to use GitHub).
2. Point it at this repo (or drag-and-drop this folder).
3. Framework preset: **None**. Build command: *(leave blank)*. Output directory: `/`.
4. Deploy — Cloudflare gives you a URL like `goservices.pages.dev` automatically (you can rename the project to control the subdomain).

Netlify and Vercel work the same way if you'd rather use those (both also give a free
`*.netlify.app` / `*.vercel.app` subdomain, which is the same "clean subdomain, not a
weird free-site domain" idea you asked for).

## What's inside

- **Header**: sticky, shrinks on scroll, mobile slide-in menu.
- **Hero**: draggable before/after "wipe clean" comparison panel (signature visual).
- **Services**: 8 home-cleaning services as image cards (custom inline SVG illustrations,
  no external image dependency/broken links) with price tags instead of a pricing table.
- **The Difference**: a second, larger draggable before/after section.
- **Flagship checklist**: Full Home Deep Cleaning checklist grid.
- **How it works / Why GoServices**: process + trust sections.
- **Reviews**: sliding, swipeable, autoplaying testimonial carousel (marked as sample data).
- **Service areas**: Bengaluru area chips.
- **FAQ**: accordion.
- **Booking**: 6-step modal wizard with validation, progress indicator, and a review/confirm
  step that hands off to WhatsApp (+91 99454 99957) pre-filled with the booking details.
- **Sticky mobile CTA bar**: Call / WhatsApp / Book, auto-hides on scroll-down.

## Editing content

All copy lives in plain JS arrays near the top of the `<script>` block:
`SERVICES`, `CHECKLIST`, `HOW`, `WHY`, `REVIEWS`, `AREAS`, `FAQS` — edit values there,
no need to touch the render/animation logic below them.

## About the logo

Your real logo is now embedded (as base64 PNG, background removed) in the header and
footer — no external file dependency, no broken links.

## About the images

All 8 service cards now use real photography (sourced from Pexels, free-to-use stock
photos) instead of illustrations, hotlinked directly to Pexels' CDN. The hero and "The
Difference" before/after sliders intentionally stay as custom SVG art — that's the
brand's signature "wipe clean" element and works better as a matched same-room
before/after than two mismatched stock photos would.

If you'd rather have these images be permanently reliable (not dependent on Pexels'
CDN staying up), download them and swap in your own photography, or ask me to
base64-embed the current ones directly into the file.

## Pricing note

Prices matched to the reference site (testgoservices.myshopify.com) where published:
1 BHK ₹3,500 · 2 BHK ₹4,500 (10% off ₹5,000) · Kitchen ₹1,500 (57% off ₹3,500) ·
Sump/Tank ₹2,500. Everything else is marked "estimated" in the code (`est:true`) and
in the UI — confirm real numbers before launch.


## About the "drag to compare" panels

These were plain SVG rectangles standing in for furniture (illustrative placeholders,
not real photos) — now replaced with real before/after photography in both spots:
the hero panel (a dirty vs. sparkling kitchen sink) and "The Difference" section
(a bathroom mid-clean vs. finished). Both are still fully draggable. They're built
from separate stock photos rather than one literal before/after shoot of the same
room, so the copy is worded as "representative" rather than claiming it's the same
physical space.
