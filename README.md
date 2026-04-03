# Nexus Systems Landing Page

Single-page landing page for Nexus Systems — an AI automation agency for local businesses.

## Setup

1. Replace all instances of `[CALENDLY_LINK_HERE]` in `index.html` with your actual Calendly booking link (appears 3 times: nav, hero, final CTA).

2. Replace `tyler@nexussystems.us` if using a different email address.

3. Add an `og-image.png` (1200x630px recommended) for social media link previews.

## Deploy to Vercel

**Option A — Vercel CLI:**

```bash
npm i -g vercel
vercel
```

Follow the prompts. Vercel auto-detects a static site.

**Option B — GitHub integration:**

1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import the repository
4. Deploy — no build settings needed

**Option C — Drag and drop:**

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag the project folder onto the page

## Deploy to Netlify

**Option A — Netlify CLI:**

```bash
npm i -g netlify-cli
netlify deploy --prod
```

**Option B — Drag and drop:**

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the project folder onto the page

## Custom Domain

After deploying, add your custom domain (e.g., `nexussystems.us`) in the Vercel or Netlify dashboard under domain settings.

## Tech

- Pure HTML, CSS, vanilla JS — no dependencies
- Google Fonts (Inter) loaded via CDN
- Scroll animations via Intersection Observer API
- Mobile-first responsive design
