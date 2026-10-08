# Understanding the Rochitra Creative Website

A plain-language guide to what you built, what each part does, and how to use it.

---

## 1. What is this website?

This is your **online portfolio and business card** as a freelance creative. A potential client lands on it, sees what you offer, looks at your work, and then contacts you by WhatsApp, Instagram or email.

It is a **single-page website**: everything is on one long page, and the menu at the top just scrolls to each section.

**Its job:** make you look premium and trustworthy, and turn visitors into enquiries.

---

## 2. The look and feel

| Element | What the visitor sees |
| --- | --- |
| Colors | Near-black background with **gold** and **electric blue** accents |
| Fonts | *Syne* for headings (bold, modern), *Outfit* for body text |
| Cards | Frosted-glass look that lifts up when hovered |
| Cursor | The normal mouse pointer is hidden and replaced by a small gold dot with a soft glow following it. It turns blue over links and buttons |
| Top bar | A thin gold-to-blue line at the very top fills up as you scroll down |
| Background | Tiny gold and blue particles float slowly in the hero area |
| Animations | Sections fade, slide or zoom in as you scroll to them |

Together these give the "dark luxury agency" feeling.

---

## 3. Section by section

### Navigation bar
Your logo on the left, links on the right: **About, Services, Portfolio, Contact**. It is transparent at first and turns into a blurred dark bar once you scroll. *(On phones the links are hidden, only the logo shows.)*

### Hero (first screen)
- A pulsing badge: **"Premium Freelance Agency"**
- Headline: **Welcome to Rochitra Creatives**
- Tagline: *Content Creation, Design & Growth Solutions for Modern Businesses*
- Two buttons:
  - **Hire Me** → jumps to Contact
  - **View Portfolio** → jumps to Portfolio

### About ("Creative Visionary")
A short introduction: you are a multi-skilled content creator and creative digital freelancer who helps brands grow with content, visuals and digital presence. Next to it is an image that turns from grayscale to color on hover.

### Services (12 cards)
1. Content Creation
2. Canva Brand Designs
3. Logo Designing
4. Website Making
5. Templates Designing
6. Banner Designing
7. Video Editing
8. Reels Editing
9. Instagram Post Designing
10. Social Media Growth
11. Best Hashtag Research
12. AI-powered Solutions

Each card has an icon, a title and a one-line description. Icons alternate gold and blue.

### Portfolio ("Recent Work")
A masonry grid of 5 project tiles. Images are grayscale until hovered; on hover a dark overlay shows the **category** and **project name** (for example "Logo Design – Luxury Real Estate Brand"). A "Start Your Project" link leads to Contact.

### Why Brands Choose Me
Five reasons, each with an icon: **Fast Delivery, Premium Quality, Creative Strategy, Trend Knowledge, Growth Focused**. On large screens a featured quote is shown beside them.

### Testimonials
Three client cards with 5-star ratings (Sarah Jenkins, David Chen, Elena Rodriguez).

### Contact ("Let's Collaborate")
Three ways to reach you:
- **WhatsApp** card
- **Instagram** card → opens `@rochitra_creative_official`
- **Email form** with Name, Email and Project Details, sent to `hellorochitracreative@gmail.com`

### Footer
Logo and "Rochitra Creative © 2026. All rights reserved."

---

## 4. What each file does

| File | Role |
| --- | --- |
| `index.html` | **The actual website.** Contains the structure, the styling and the JavaScript all in one file |
| `Logo.png` | Your logo (1254 × 1254 px), shown in the navbar and footer |
| `style.css` | An alternate stylesheet with **light mode and dark mode** colors. **Not connected** to the page right now |
| `script.js` | An alternate script that adds a **light/dark toggle**. **Not connected** right now, and it would error if connected because the toggle button isn't in `index.html` |

So today the live site is **dark mode only**, and everything it needs is inside `index.html`.

---

## 5. How it works (simple version)

- **Tailwind CSS** (loaded from the internet) provides ready-made classes like `text-xl` or `grid`, so layout is written directly in the HTML.
- **Font Awesome** supplies all the icons.
- **AOS** makes sections animate in as you scroll.
- **A small JavaScript block** handles: the navbar blur, the scroll progress bar, the custom cursor, and the floating particles drawn on a `<canvas>`.

Nothing is stored and nothing is sent to a server, so there is no database or backend to maintain.

---

## 6. What it is useful for

- **Getting clients:** one link you can put in your Instagram bio, WhatsApp status, business card or proposals
- **Credibility:** looks like an agency, not just an individual
- **Showing services clearly:** clients see all 12 offerings at a glance
- **Collecting enquiries:** three contact routes, so visitors can pick what they prefer
- **Low cost:** static site, free to host on GitHub Pages, Netlify or Vercel

---

## 7. Things to fix before sharing it widely

1. **WhatsApp link is empty.** It points to `https://wa.me/` with no number, so clients cannot reach you that way. Add your number: `https://wa.me/91XXXXXXXXXX`
2. **Portfolio images are stock photos** from Unsplash and the project names are examples. Replace them with your real work.
3. **Testimonials are placeholders.** Showing invented reviews as real client feedback can mislead visitors, so replace them with genuine ones (or remove the section until you have some).
4. **The email form opens the visitor's email app** instead of sending directly (`mailto:`). Many visitors will not complete it. A form service like Formspree or Web3Forms fixes this.
5. **Mobile menu:** the navigation links are hidden on small screens. Consider adding a hamburger menu.
6. **Unused files:** either connect `style.css` and `script.js` (with a theme toggle button) or delete them to keep the project tidy.
7. **Hero text says "Rochitra Creatives"** (with an s) while the brand and title say "Rochitra Creative". Pick one spelling.

---

## 8. Quick edits cheat sheet

| I want to... | Do this in `index.html` |
| --- | --- |
| Change my email | Edit `mailto:hellorochitracreative@gmail.com` in the `<form>` tag |
| Add WhatsApp number | Edit `href="https://wa.me/"` |
| Add a service | Copy a `glass-card` block in the Services section and change icon, title, text |
| Change portfolio work | Replace the `src="https://images.unsplash.com/..."` image and the overlay text |
| Change colors | Edit `--neon-gold`, `--neon-blue`, `--dark-bg` at the top of `<style>` |
| Change headline | Edit the text inside the `<h1>` in the Hero section |
| Change logo | Replace `Logo.png` with a new image of the same name |
