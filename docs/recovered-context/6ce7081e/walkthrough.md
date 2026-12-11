# Walkthrough: Path-Based Routing, Vercel Rewrites & Open Graph Pre-Rendering

Successfully migrated from hash-based routing (`/#blogs/slug`) to clean, SEO-friendly HTML5 path routing (`/blogs/slug`), implemented backward-compatibility redirects for existing social links, configured Vercel rewrites to prevent 404s, and created an automated build-time static pre-renderer (`scripts/prerender.js`) for rich Open Graph and Twitter Card link previews.

---

## 1. Summary of Changes

### A. Routing & Backward Compatibility (`src/App.jsx`)
- **Direct Path Navigation**: Updated `handleRouting` to match `/blogs/:slug`, `/portfolio/:slug`, and `/admin`. Direct visits now open the appropriate article modal reader or admin studio immediately.
- **Backward Compatibility Redirects**: Added an instant redirect check: if a visitor arrives via legacy URLs like `/#blogs/article-slug` or `/#portfolio/project-slug` or `/#admin`, `window.history.replaceState` automatically rewrites the URL to `/blogs/article-slug` and opens the modal.
- **Browser History Integration**: Replaced `window.location.hash` mutations with `window.history.pushState` on article selection and modal closure. Added `popstate` listeners so the browser's Back and Forward buttons navigate in and out of articles smoothly.
- **Client Document Title Syncing**: Synchronized `document.title` to `${article.title} | Rohit Curiosity` when reading an article and reverted to the brand title when on the homepage.

### B. Canonical & Share URLs (`src/components/ContentModalReader.jsx`)
- Updated `canonicalUrl` to use standard clean paths: `https://rohitcuriosity.com/blogs/${slug}`.
- Updated Medium Story Import canonical helper link, LinkedIn Executive Summary copy, and the Copy Link tool to output clean path URLs.

### C. Vercel Configuration (`vercel.json`)
- Created `vercel.json` with clean URL rewrites:
  - `/blogs/:slug` &rarr; `/blogs/:slug/index.html`
  - `/portfolio/:slug` &rarr; `/portfolio/:slug/index.html`
  - `/blogs` &rarr; `/blogs/index.html`
  - `/portfolio` &rarr; `/portfolio/index.html`
  - `/(.*)` &rarr; `/index.html` (SPA fallback)
- Added security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`) and asset cache control headers.

### D. Automated Open Graph & SSG Pre-Renderer (`scripts/prerender.js`)
- Created `scripts/prerender.js` which executes automatically during `npm run build`.
- For each blog post and portfolio project, it:
  1. Reads frontmatter metadata (title, excerpt, author, date, coverImage, tags).
  2. Injects unique `<meta property="og:title">`, `<meta property="og:description">`, `<meta property="og:image">`, `<meta property="og:url">`, `<meta name="twitter:card">`, `<link rel="canonical">`, and Schema.org JSON-LD structured data into the static HTML template.
  3. Writes pre-rendered static HTML files to `dist/blogs/[slug]/index.html` and `dist/portfolio/[slug]/index.html`.
  4. Automatically generates `dist/sitemap.xml` with all 10 site routes and `dist/robots.txt`.

### E. Build Script & Base HTML
- Updated `package.json`: `"build": "vite build && node scripts/prerender.js"`.
- Updated `index.html` with default fallback Open Graph tags for the homepage.

---

## 2. Verification Results

### Build & Pre-Render Test
Ran `npm run build` with zero errors:
```
✓ 4784 modules transformed.
✓ built in 28.56s

🚀 [prerender] Starting static HTML & Open Graph generation...

📄 [prerender] Found 2 blog article(s).
   ✓ Generated: /blogs/it-was-the-best-of-times-it-was-the-worst-of-times/index.html (OG: "It was the best of times, it was the worst of times ...")
   ✓ Generated: /blogs/why-do-indian-corporates-borrow-in-foreign-currencies/index.html (OG: "Why Do Indian Corporates Borrow in Foreign Currencies?")
   ✓ Generated: /blogs/index.html
💼 [prerender] Found 3 portfolio project(s).
   ✓ Generated: /portfolio/curiosity-knowledge-engine/index.html (OG: "OmniContext: Autonomous Knowledge Synthesizer for Research Teams")
   ✓ Generated: /portfolio/fintech-intelligence-dashboard/index.html (OG: "AlphaPulse: Real-Time Institutional Liquidity & Macro Radar")
   ✓ Generated: /portfolio/venture-fund-allocation-model/index.html (OG: "VentureSim: Dynamic Cap Table & Fund Return Optimization Engine")
   ✓ Generated: /portfolio/index.html
   ✓ Updated: /index.html with default Open Graph tags

🗺️  [prerender] Generated sitemap.xml (10 routes)
🤖 [prerender] Generated robots.txt

✨ [prerender] Static Open Graph pre-rendering completed successfully!
```

### Generated HTML Verification
Verified [`dist/blogs/why-do-indian-corporates-borrow-in-foreign-currencies/index.html`](file:///C:/Users/rohit.gajare/.gemini/antigravity/scratch/curiosity-inc/dist/blogs/why-do-indian-corporates-borrow-in-foreign-currencies/index.html):
- **Title**: `Why Do Indian Corporates Borrow in Foreign Currencies? | Rohit Curiosity`
- **OG Title**: `Why Do Indian Corporates Borrow in Foreign Currencies? | Rohit Curiosity`
- **OG Image**: `https://rohitcuriosity.com/images/img_1788688398193_headerfxborrowing.jpg`
- **OG Description**: `An analytical deep dive into why Indian corporates borrow offshore, deconstructing currency risk, interest rate parity failures, and the impact of RBI interventions on funding arbitrage.`
- **Canonical**: `https://rohitcuriosity.com/blogs/why-do-indian-corporates-borrow-in-foreign-currencies`
- **JSON-LD**: Valid `schema.org/BlogPosting` payload with author and date.
