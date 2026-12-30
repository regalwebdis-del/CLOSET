# Regal Webdis — Premium Luxury Streetwear Website

A fully hand-crafted premium streetwear brand website. Pure HTML5, CSS3, and Vanilla JavaScript — no frameworks, no build step.

## Structure
```
regal-webdis/
├── index.html          Home
├── shop.html           Product catalog with filters
├── collections.html    Six curated collections
├── lookbook.html       Editorial lookbook
├── about.html          Brand story
├── contact.html        Contact form + info
├── css/
│   ├── style.css       Design system, layout, components
│   ├── animations.css  Scroll reveal, logo draw, page transitions
│   └── responsive.css  Mobile-first breakpoints
├── js/
│   ├── products.js     Product catalog data
│   ├── script.js       Cart, wishlist, filters, modal, forms
│   └── animations.js   Loader, cursor, scroll reveal, counters, ripple, parallax
├── assets/
│   ├── logo.svg        Full animated logo
│   └── favicon.svg     Favicon
├── images/ videos/ icons/   (folders for user assets)
```

## Features
- Animated loading screen with logo draw
- Custom mouse cursor with hover states
- Sticky nav that changes on scroll
- Hero with auto-zoom and animated scroll indicator
- Product grid with filters, sort, wishlist, quick view, add-to-cart
- Persistent cart & wishlist (localStorage)
- Animated counters, ripple buttons, parallax, scroll reveal
- Newsletter + contact forms with toast feedback
- Back-to-top, page transitions, smooth scroll
- Fully responsive (mobile-first)
- Lazy-loaded images
- SEO-friendly semantic HTML with unique meta per page

## Run
Open `index.html` in any modern browser, or serve locally:
```bash
python3 -m http.server 8080
```

## Branding
- Primary: #000000 / #FFFFFF / #F5F5F5 / #1E1E1E
- Accent: Deep Crimson #B11226
- Typography: Cormorant Garamond (display) + Inter (body), loaded from Google Fonts
