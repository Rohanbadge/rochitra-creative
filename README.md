# Rochitra Creative

A single-page, dark-themed portfolio website for **Rochitra Creative**, a freelance digital creative agency offering content creation, design, video editing and social media growth services.

The site is built with plain HTML, Tailwind CSS (via CDN) and a little vanilla JavaScript. There is no build step and no backend: open `index.html` in a browser and it works.

## Features

- **Hero section** with an animated particle background and two calls to action (Hire Me, View Portfolio)
- **About** section introducing the creator
- **Services** grid with 12 service cards
- **Portfolio** masonry grid with hover overlays showing project type and title
- **Why Choose Me** section with 5 selling points and a featured quote
- **Testimonials** section with 3 client cards
- **Contact** section with WhatsApp, Instagram and an email form
- **Visual polish:** custom gold cursor dot with a glow that follows the mouse, a scroll progress bar, a navbar that blurs on scroll, scroll-reveal animations (AOS) and glassmorphism cards

## Tech stack

| Purpose | Tool |
| --- | --- |
| Layout and styling | [Tailwind CSS](https://tailwindcss.com) (CDN) plus custom CSS in `index.html` |
| Icons | Font Awesome 6.4 |
| Scroll animations | AOS 2.3.1 |
| Fonts | Outfit and Syne (Google Fonts) |
| Interactivity | Vanilla JavaScript (canvas particles, cursor, scroll effects) |

## Project structure

```
rochitra-creative/
├── index.html   # The whole website (HTML + inline CSS + inline JS)
├── Logo.png     # Brand logo, used in the navbar and footer
├── style.css    # Not linked yet: light/dark theme version of the styles
└── script.js    # Not linked yet: light/dark theme version of the scripts
```

> **Note:** `index.html` currently contains its own inline `<style>` and `<script>`. It does **not** load `style.css` or `script.js`. Those two files are an alternate version that adds a light/dark theme toggle, but the toggle button (`#theme-toggle`) does not exist in `index.html` yet. See [Customizing](#customizing) below.

## Run locally

No installation needed.

1. Clone the repository:
   ```bash
   git clone https://github.com/Rohanbadge/rochitra-creative.git
   cd rochitra-creative
   ```
2. Open `index.html` in your browser, or start a small local server:
   ```bash
   python3 -m http.server 8000
   ```
   then visit <http://localhost:8000>.

An internet connection is needed because Tailwind, Font Awesome, AOS, Google Fonts and the sample images load from CDNs.

## Deploy

Because it is a static site, it can be hosted for free on:

- **GitHub Pages:** Settings → Pages → deploy from the `main` branch, root folder
- **Netlify** or **Vercel:** drag and drop the folder or connect the repository

## Customizing

**Contact details**
- Email: change the address in the form's `action="mailto:..."` in the Contact section
- WhatsApp: the link is currently `https://wa.me/` with no number. Add yours, for example `https://wa.me/91XXXXXXXXXX`
- Instagram: update the link in the Contact section

**Content**
- **Services:** copy one of the `glass-card` blocks in the Services section and change the icon, title and text
- **Portfolio:** replace the Unsplash image URLs with your real work, and update the category and title in each overlay
- **Testimonials:** the three testimonials and the featured quote are placeholders. Replace them with real client feedback
- **Colors:** edit `--neon-gold`, `--neon-blue` and `--dark-bg` at the top of the `<style>` block in `index.html`

**Light/dark theme (optional)**
To enable the theme version, add a toggle button with `id="theme-toggle"` and an icon with `id="theme-icon"` to the navbar, link `style.css` and `script.js` in place of the inline code, and add `theme-logo` handling for the logo if wanted.

## Known gaps to fix before going live

- WhatsApp link has no phone number
- Portfolio images and testimonials are sample content
- The email form uses `mailto:`, which opens the visitor's email app instead of sending directly. For direct submissions, use a service such as Formspree or Web3Forms
- `style.css` and `script.js` are unused (see the note above)

## Contact

- Instagram: [@rochitra_creative_official](https://www.instagram.com/rochitra_creative_official/)
- Email: hellorochitracreative@gmail.com

---

© 2026 Rochitra Creative. All rights reserved.
