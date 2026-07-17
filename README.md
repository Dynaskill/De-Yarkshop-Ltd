# DE YARKSHOP LTD - Website

A premium, dark-luxury business website built with vanilla HTML5, CSS3, and JavaScript. No frameworks, no build step required.

## Structure

```
project/
├── index.html
├── about.html
├── services.html
├── portfolio.html
├── pricing.html
├── faq.html
├── contact.html
├── privacy.html
├── refund-policy.html
├── terms.html
├── 404.html
├── thank-you.html
├── css/
│   ├── style.css        Core design system: variables, typography, layout, components
│   ├── responsive.css    Breakpoints for desktop, laptop, tablet, mobile, ultra-wide, foldable
│   ├── animations.css    Keyframes and scroll-reveal utility classes
│   └── utilities.css     Small helper classes
├── js/
│   ├── main.js        Loading screen, cookie banner, accordion, filters, calculator
│   ├── navbar.js       Sticky navbar, mega menu, mobile drawer
│   ├── scroll.js       Scroll progress bar, back-to-top, before/after slider
│   ├── form.js        Contact form validation and submission
│   └── animations.js    Scroll reveals, counters, parallax, magnetic buttons, custom cursor
├── assets/
│   ├── images/
│   ├── icons/          favicon.svg
│   ├── logos/
│   └── portfolio/
└── README.md
```

## Deploying

This is a fully static site. Upload every file and folder to any standard web host (Netlify, Vercel static hosting, cPanel, GitHub Pages, etc.) and the site will run with no build step.

## Notes for launch

- Replace the placeholder Google Map on the Contact page with a real embedded map for your business address.
- Add real client photos, logos, and portfolio screenshots into `assets/` and swap them into the relevant `<img>`/background elements.
- Connect the contact form (`js/form.js`) to a real form backend or email service (e.g. Formspree, a serverless function, or your CRM's API) - it currently simulates a successful submission.
- Update `sameAs` in the Organization schema (in `build.py` / each page's `<head>`) with real social profile URLs once available.
- Review and update the legal pages (Privacy Policy, Refund Policy, Terms & Conditions) with your registered business details before publishing.

## Design system

Colors, type scale, spacing, and motion timing are all defined as CSS custom properties at the top of `css/style.css`, so the whole site can be restyled from one place.
