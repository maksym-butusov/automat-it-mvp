# automat-it.com — static MVP mirror

Faithful static copy of `https://www.automat-it.com/` home + `/about/` pages, scraped from
production on **2026-04-21**. Built as the Phase-1 MVP for the WordPress → static migration
(see `/MIGRATION_PLAN.md` at repo root, if written).

## What's in here

```
.
├── index.html              Home page
├── about/index.html        About page
├── wp-content/             ~150 locally-hosted images/CSS/JS/fonts (referenced by the two pages)
├── wp-includes/            WordPress core JS (jQuery + migrate, used by Elementor)
├── clean.py                Post-processing script (strips ?ver= suffixes, removes GTM/HubSpot/Clarity/LinkedIn)
└── README.md               (this file)
```

**Total:** 226 files, ~14 MB. No JS frameworks, no build step.

## Running locally

```sh
cd migration/static-site
python3 -m http.server 8765
# open http://localhost:8765/          → home
# open http://localhost:8765/about/    → about
```

Any static HTTP server works — no SSR, no backend, no database.

## What's stripped vs what's kept

**Removed** from the mirror (safe to remove — these are pure tracking/marketing):
- Google Tag Manager (GT-MJMDMQT, GTM-NLXBMHR4, GTM-NZKS4KWR)
- HubSpot tracking (js-eu1.hs-scripts.com/139531880.js)
- Microsoft Clarity
- LinkedIn Insight Tag
- WordPress emoji polyfill
- DNS-prefetch hints to analytics hosts

**Kept** (needed for layout/interactivity):
- jQuery + jquery-migrate (Elementor runtime dep)
- Elementor frontend JS + Swiper carousel lib
- Elementor + Elementor Pro CSS
- JetEngine frontend CSS
- Hello Elementor theme CSS
- WPML language-switcher assets (unused on this build, but harmless)

## What links go where

Internal nav to home (`/`) and About (`/about/`) stays **inside** the static site.
All other links in the header/footer (Services, Solutions, Careers, Contact, blog posts,
case studies, language variants `/de/` `/fr/` `/es/`) are left as absolute
`https://www.automat-it.com/...` URLs, so clicking them takes the user to the **live production site**.

This is intentional for an MVP: visitors see the real home + about on static hosting, and any
deeper navigation opens the still-live WordPress site. To add more pages to the static copy,
re-run the wget command below with additional URLs, then re-run `clean.py`.

## Deploy options

Pick whichever matches your comfort. Free tiers cover this bundle size easily.

### 1. Netlify (drag-drop, ~30 sec)
```
# Just drag the static-site/ folder onto https://app.netlify.com/drop
# You get a https://<random>.netlify.app URL immediately.
# Add a custom domain later under Site settings → Domain management.
```

### 2. Netlify (CLI, scriptable)
```sh
npx netlify-cli deploy --dir=. --prod
```

### 3. Vercel
```sh
npx vercel --prod
```

### 4. S3 + CloudFront (DevOps-idiomatic)
Create a private bucket with CloudFront in front. Rough shape:

```sh
aws s3 sync . s3://automat-it-static-mvp/ --delete \
  --exclude ".*" --exclude "*.py" --exclude "*.md"
aws cloudfront create-invalidation --distribution-id <id> --paths "/*"
```

Content-types: S3 sets sensible defaults by extension; `.html` → `text/html`, `.css` → `text/css`,
`.woff2` → `font/woff2`. No custom manifest needed.

### 5. Cloudflare Pages
```sh
npx wrangler pages deploy . --project-name=automat-it-static-mvp
```

### 6. GitHub Pages
Commit this directory as the contents of a `gh-pages` branch or a `/docs` folder on `main`,
then enable Pages in repo settings.

## How the mirror was produced

```sh
wget \
  --execute robots=off \
  --user-agent="Mozilla/5.0 (Macintosh; Intel Mac OS X 14_0) AppleWebKit/605.1.15 ..." \
  --page-requisites \
  --span-hosts --domains=automat-it.com,www.automat-it.com,fonts.googleapis.com,fonts.gstatic.com \
  --convert-links --adjust-extension --no-clobber \
  https://www.automat-it.com/ \
  https://www.automat-it.com/about/
python3 clean.py
```

To add another page later (e.g. Services):

```sh
wget --execute robots=off --page-requisites --span-hosts \
  --domains=automat-it.com,www.automat-it.com --convert-links --adjust-extension --no-clobber \
  https://www.automat-it.com/services/
python3 clean.py
```

## Known limitations

- **Full-fidelity scrape, Elementor included.** The HTML retains every Elementor CSS class and
  inline `<style>` block. If/when you want a lighter bundle, hand-extract sections into clean
  semantic HTML — but for an MVP/demo this is the fastest path to pixel-identical output.
- **Forms don't submit.** The live site has form widgets that POST to WordPress endpoints; in
  this static copy those endpoints don't exist. The home + About pages as currently built don't
  have forms on them (CTAs link to `/contact-us/` which is out of scope for MVP), so this isn't
  an issue today.
- **Language switcher points to live.** `/de/`, `/fr/`, `/es/` variants aren't in the mirror.
- **Content freshness.** This was scraped on 2026-04-21. If the live site changes, re-run the
  wget command and `clean.py` to refresh.
- **Local WP dump is a separate asset.** The full local codebase at
  `/Users/mbutusov/Downloads/automatit_wp/` and SQL dump at
  `/Users/mbutusov/Downloads/automatit_wp.sql` were **not** used for this MVP — they are the
  source for Phase-3 full-content migration (pulling case studies, team, testimonials, blog
  posts into a CMS). They remain available and intact.
