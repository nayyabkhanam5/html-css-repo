# Clothing Store — Premium Fashion & Apparel
 
A fully responsive clothing store landing page built with pure HTML and CSS. No frameworks, no JavaScript libraries, no build tools — just clean, hand-crafted markup and styling.
 
---
 
##  Project Structure
 
```
clothing-store/
├── index.html
└── style.css
```
 
---
 
##  Live Sections
 
The page is organized into the following sections, each accessible via smooth-scroll navigation:
 
| Section | Description |
|---|---|
| **Header** | Sticky glassmorphic navbar with logo, nav links, search, cart, and login |
| **Hero** | Full-viewport banner with headline, subtitle, and a CTA button |
| **About Us** | Three-column card grid covering Women, Men, and Kids & Home |
| **Promo Banner** | Bold clearance sale section with a background image overlay |
| **Features** | Two-column layout highlighting store benefits (pricing, shipping, etc.) |
| **Products** | Product card grid with hover overlays and name badges |
| **Collection Gallery** | Masonry-style photo grid showcasing the collection |
| **Testimonials** | Carousel of customer reviews with prev/next controls and dot indicators |
| **Contact** | Office image, contact details, and a newsletter subscription widget |
| **Footer** | Multi-column footer with links, brand info, and a back-to-top button |
 
---
 
##  Design System
 
All design tokens are defined as CSS custom properties in `:root` inside `style.css`, making the theme easy to update from a single place.
 
### Color Palette
 
| Token | Value | Usage |
|---|---|---|
| `--primary` | `#1a6fdf` | Buttons, links, accents |
| `--primary-hover` | `#0c57bc` | Hover states |
| `--primary-light` | `#e6f0fa` | Subtle backgrounds |
| `--text-dark` | `#121824` | Headings and body text |
| `--text-medium` | `#4a5568` | Secondary descriptions |
| `--text-light` | `#a0aec0` | Placeholders and muted labels |
| `--bg-white` | `#ffffff` | Page background |
| `--bg-light` | `#f5f8fc` | Section alternating backgrounds |
| `--bg-dark` | `#0f141e` | Footer background |
| `--accent-red` | `#d90429` | Sale badges and clearance labels |
 
### Typography
 
| Token | Font | Usage |
|---|---|---|
| `--font-heading` | `Outfit` (Google Fonts) | All headings (`h1`–`h6`) |
| `--font-body` | `Inter` (Google Fonts) | Body text and UI labels |
 
### Shadows & Transitions
 
- `--shadow-sm`, `--shadow-md`, `--shadow-lg` — layered box shadows for depth
- `--transition-smooth` — `all 0.4s cubic-bezier(0.16, 1, 0.3, 1)` used site-wide for consistent motion
---
 
##  CSS Features Used
 
- **CSS Custom Properties** — central design token system in `:root`
- **Flexbox & CSS Grid** — used for all layouts (header, cards, gallery, footer)
- **`clamp()`** — fluid responsive font sizes (e.g. hero title)
- **`backdrop-filter`** — glassmorphism effect on the sticky header
- **CSS Transitions & Transforms** — hover effects on cards, buttons, images, and links
- **`::after` pseudo-elements** — decorative underlines on section titles and nav links
- **Custom scrollbar** — styled via `::-webkit-scrollbar`
- **`scroll-behavior: smooth`** — native smooth scrolling between sections
- **Media queries** — responsive breakpoints at `1024px`, `768px`, and `480px`
---
 
##  Responsive Breakpoints
 
| Breakpoint | Layout Changes |
|---|---|
| `≤ 1024px` | Nav collapses, grid columns reduce, hero text resizes |
| `≤ 768px` | Mobile hamburger menu appears, single-column stacking begins |
| `≤ 480px` | Further padding/font reductions, newsletter input narrows |
 
---
 
## Getting Started
 
No installation or build step required.
 
1. Clone or download the repository.
2. Open `index.html` in any modern web browser.
```bash
# Example using VS Code Live Server
code .
# Then click "Go Live" in the bottom status bar
```
 
> The page loads Google Fonts from a CDN, so an internet connection is needed for correct typography rendering. All images are loaded from Unsplash via URL.
 
---
 
##  External Assets
 
| Asset | Source |
|---|---|
| Fonts (Outfit, Inter) | [Google Fonts](https://fonts.google.com) |
| Photography | [Unsplash](https://unsplash.com) (loaded via URL, not bundled) |
| Icons | Inline SVG (no external icon library needed) |
 
---
 
##  Browser Support
 
Compatible with all modern browsers that support CSS custom properties and `backdrop-filter`:
 
- Chrome / Edge (latest)
- Firefox (latest)
- Safari (latest)