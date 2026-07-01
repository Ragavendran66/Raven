# Raven — Website Project

## Files
- `index.html` — page structure & content (text, sections, links)
- `style.css` — all styling, colors, fonts, layout, animations
- `script.js` — scroll-reveal animation logic

## How to preview
Just open `index.html` directly in your browser (double-click it), or in VS Code use the **Live Server** extension for auto-refresh while editing.

## Where to make common edits

| Change you want | Where to look |
|---|---|
| Headline text ("Create. Automate. Grow.") | `index.html`, inside `<section class="hero">` |
| Email address | `index.html`, search for `mailto:` (appears twice) |
| Colors (red, black, cream, gradient) | top of `style.css`, inside `:root { ... }` |
| Fonts | `<link href="https://fonts.googleapis.com/...">` in `index.html`, and `font-family` values in `style.css` |
| Services list (names/descriptions) | `index.html`, inside `<section class="services">` — each is a `.service-row` |
| Cube rotation speed | `style.css`, search for `@keyframes spin` and the `.cube` animation duration (currently `16s`) |
| Marquee scrolling text | `index.html`, inside `.marquee-track` |
| Process steps | `index.html`, inside `<section class="approach">` |
| Client reviews | `index.html`, inside `<section class="reviews">` — each is a `.review-card` (quote, name, role, initials) |
| Contact section | `index.html`, inside `<section class="contact">` |

## Notes
- The site is fully responsive; mobile breakpoint styles are at the bottom of `style.css` (`@media(max-width:900px)`).
- Animations respect `prefers-reduced-motion` automatically.
- No build step needed — plain HTML/CSS/JS, works anywhere (GitHub Pages, Netlify, Vercel, or any static host).
