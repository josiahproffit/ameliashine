# Amelia Shine Cleaning Services — Website

The website for Amelia Shine Cleaning Services, a family-owned residential and commercial cleaning company serving Amelia Island, Fernandina Beach, Yulee, Callahan, and Hilliard, FL since 1995. Static HTML/CSS/JS, no build step, no dependencies.

## What's inside

```
├── index.html                       Home
├── about.html                       About (Anna Santana's story, team, values)
├── residential-cleaning.html        Service page
├── deep-cleaning.html               Service page
├── move-in-move-out-cleaning.html   Service page
├── commercial-cleaning.html         Service page
├── pricing.html                     Packages (no prices, quote-based)
├── service-areas.html               Amelia Island, Fernandina Beach, Yulee, Callahan, Hilliard
├── faq.html                         FAQs with FAQPage schema
├── contact.html                     Full quote request form
├── 404.html
├── sitemap.xml
├── robots.txt
└── assets/
    ├── css/style.css                Full design system
    ├── js/main.js                   Nav, scroll reveal, FAQ accordion, form handling
    └── images/                      Real photos, all slots filled
```

## Publishing to GitHub Pages

1. In this repo, go to **Settings → Pages**.
2. Set the source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Save. The site will publish at `https://<your-username>.github.io/ameliashine/`.

If you want a custom domain later, add a `CNAME` file containing just your domain name, and update `<link rel="canonical">`, the Open Graph `og:url` tags, the JSON-LD schema `url` fields, `sitemap.xml`, and `robots.txt` to match (they currently all point to the intended domain `https://ameliashinecleaning.com`).

## The contact form

The quote request form on `contact.html` is fully built out (all fields, validation, success state) but has **no backend** — it's a static site. To make it actually deliver leads, wire the `<form id="quote-form">` up to a form backend such as:

- [Formspree](https://formspree.io) — add `action="https://formspree.io/f/yourFormId"` and `method="POST"` to the form tag.
- Netlify Forms — if hosting on Netlify instead of GitHub Pages, add `data-netlify="true"` and a hidden `form-name` input.
- A custom endpoint of your choice.

Right now, submitting shows a client-side "Thanks!" success message via `assets/js/main.js` without sending data anywhere.

## Design system

Colors, spacing, radii, and shadows are defined as CSS custom properties at the top of `assets/css/style.css` — change the brand colors there (`--pink`, `--blue`, etc.) to re-theme the whole site at once.
