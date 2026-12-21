# 25TH CHIC

**A little luxury, just for her.**

[![CI](https://github.com/Dev-scripture/25th-CHIC/actions/workflows/ci.yml/badge.svg)](https://github.com/Dev-scripture/25th-CHIC/actions/workflows/ci.yml)
[![HTML5](https://img.shields.io/badge/HTML5-single%20page-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-hand--written-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-no%20dependencies-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)

**[Live storefront →](https://dev-scripture.github.io/25th-CHIC/)**

A storefront for a small jewellery, bags and shoes label: an editorial front page,
a filterable collection, a search field and an enquiry bag that turns into a
prefilled WhatsApp order. One HTML file, one folder of photographs, no build step
and no framework.

The look is warm and restrained — ivory paper, deep espresso ink, muted gold,
Cormorant Garamond over DM Sans, generous white space and photography given room
to breathe.

![25TH CHIC homepage](docs/chic-home.jpg)

| The collection | The enquiry bag |
| --- | --- |
| ![Product grid with filters](docs/chic-shop.jpg) | ![Enquiry bag drawer](docs/chic-cart.jpg) |

<p align="center">
  <img src="docs/chic-mobile.jpg" alt="25TH CHIC on a phone" width="300">
</p>

---

## What is in it

**The storefront**

- Announcement bar, sticky header with search and bag, and a full-bleed hero.
- Trust strip, three collection cards (Jewellery, Bags, Shoes) and a scrolling
  brand marquee.
- Product grid generated from a single data array, with category filters and
  instant search.
- Product cards with quick-add, hover states and lazy-loaded photography.
- Brand story, three service cards, closing call to action and a full footer with
  delivery, payment and returns information.

**The enquiry bag**

- Pieces are added to a bag stored in `localStorage`, so it survives a reload.
- The bag shows a running count in the header and in the mobile tab bar.
- Checking out opens WhatsApp with the selected pieces and their quantities
  written into the message — the shop never asks for card details and never
  pretends to take payment.

**The details**

- Mobile-first layout with an iOS-style bottom tab bar, safe-area insets and
  thumb-sized controls.
- Reduced-motion support, visible focus styles, labels on every icon button and
  alt text on every photograph.
- No tracking scripts, no cookie banner, no third-party JavaScript.

---

## Stack

| Layer | Choice |
| --- | --- |
| Markup | A single `index.html` — sections, cart drawer, tab bar |
| Styling | Hand-written CSS inside the same file, custom properties throughout |
| Behaviour | Vanilla JavaScript: catalogue rendering, filters, search, bag |
| Imagery | Local photographs in `assets/products`, brand mark in `assets/brand` |
| Fonts | Cormorant Garamond and DM Sans from Google Fonts |
| Hosting | GitHub Pages, deployed from the repository root |
| Checks | A dependency-free structural check run by GitHub Actions |

---

## Project structure

```
25th-CHIC/
├── index.html              markup, styles and behaviour in one file
├── assets/
│   ├── brand/              25TH CHIC logo
│   └── products/           sixteen product photographs
├── docs/                   README screenshots
└── scripts/check-site.mjs  structure, alt text and asset checks
```

---

## Run it locally

There is nothing to install. Open the page directly:

```
start index.html        # Windows
open index.html         # macOS
```

Or serve the folder if you prefer real URLs:

```bash
npx serve .
```

## Editing the collection

Products live in one array near the bottom of `index.html`:

```js
const products = [
  {
    id: "bracelet-set",
    name: "Charm Detail Bracelet Set",
    category: "Jewellery",          // must match a filter button
    desc: "Two delicate gold-tone bracelets with playful charms.",
    alt: "Two gold-tone charm bracelets",
    image: "jewelry-charm-bracelets.jpeg"   // inside assets/products
  }
];
```

Add a photograph to `assets/products`, add an entry to the array and the grid,
filters, search and enquiry message all pick it up.

The WhatsApp number used by the bag, the floating button and the footer link is a
single constant:

```js
const WHATSAPP_NUMBER = "2349013796658";
```

## Checks

```bash
node scripts/check-site.mjs
```

The script verifies the document structure, that every image has alt text, that
no insecure links are present and that every local file the page references
exists. GitHub Actions runs the same check on every push and pull request.

---

## Deployment

The site is static, so GitHub Pages serves it straight from `main`:

1. **Settings → Pages → Build and deployment**
2. Source: **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)`

The live URL is <https://dev-scripture.github.io/25th-CHIC/>.

---

## Notes

- Product names, descriptions and the label itself are fictional demonstration
  content for a portfolio piece.
- Photography is used for demonstration only; replace it with the label's own
  images before selling anything.
- Orders are enquiries, not payments. Confirm availability, price and delivery in
  the WhatsApp conversation.

## Licence

The code may be used as a portfolio reference. Fonts and photography keep their
original licences. Replace the brand, copy and imagery before commercial use.
