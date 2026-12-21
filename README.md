# AVENUES website

Concept website for AVENUES, a brand storytelling consultancy. Designed and built by TINKR.

Concept: **The Avenue + The Moving Canvas**. The site unfolds as a journey of chapters (avenues) as you scroll.

## What's here

- `index.html`: the whole site in one file (HTML, CSS and JavaScript)
- `img/`: photography for the six service worlds and the three case studies (WebP)

## Sections

1. **Opening**: the headline is cut into rotating concentric rings that line up as you scroll, then split open into an avenue.
2. **Purpose**: the type stretches from condensed and light to full bold.
3. **Marquee**: the six service names, skewing with scroll speed.
4. **The six avenues**: a 3D corridor of service worlds, each with its own colour and image.
5. **Method**: a winding road through Discover, Design, Deliver and Drive.
6. **Work**: a horizontal gallery of case studies that open full screen.
7. **Manifesto**: the avenues converge into the brand belief.
8. **Insights, contact and enquiry form**, plus the privacy policy (`#privacy`) and terms & conditions (`#terms`).

## Libraries (loaded from CDN)

- GSAP 3.12.5 + ScrollTrigger: scroll-driven animation
- Lenis 1.1.13: smooth scrolling
- Google Fonts: Archivo (variable width and weight)

Without these libraries, or with reduced motion turned on, the site still shows all its content as a static page.

## Run locally

No build step. Serve the folder with any static server:

```bash
npx serve .
```

This repo can be deployed as-is to Vercel, Netlify or GitHub Pages.

## Before launch

- Replace the placeholder case studies, insight articles and contact details with AVENUES' real content.
- Connect the enquiry form to a backend or CRM. It currently shows a confirmation message and sends nothing.
- Have AVENUES' legal adviser review the privacy policy and terms. They still need the registered entity name, address, governing law and contact emails.
- Check the colour palette against AVENUES' logo and brand guidelines.
