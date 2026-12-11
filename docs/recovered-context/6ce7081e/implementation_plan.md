# Implementation Plan: Path-Based Routing, Vercel Rewrites & Open Graph Pre-Rendering

Migrate from hash-based routing (`/#blogs/slug`) to clean HTML5 path-based routing (`/blogs/slug`), configure Vercel routing to prevent 404s, provide automatic backward-compatibility redirects for legacy links, and implement static build-time Open Graph / Twitter Card meta tag generation (SSG) so social media crawlers (LinkedIn, Twitter/X, WhatsApp, Facebook, iMessage) render rich previews.

## Proposed Changes

### 1. Build-Time Static Pre-Renderer & OG Generator (`scripts/prerender.js`)
- Create `scripts/prerender.js` that executes automatically after `vite build` during `npm run build`.
- Reads all blog markdown files (`src/content/blogs/*.md`) and portfolio markdown files (`src/content/portfolio/*.md`).
- Generates dedicated `dist/blogs/[slug]/index.html` and `dist/portfolio/[slug]/index.html` files with exact article metadata:
  - `<title>`, `<meta name="description">`
  - `<meta property="og:title">`, `<meta property="og:description">`, `<meta property="og:image">`, `<meta property="og:url">`, `<meta property="og:type" content="article">`
  - `<meta name="twitter:card" content="summary_large_image">`, `<meta name="twitter:title">`, `<meta name="twitter:description">`, `<meta name="twitter:image">`
  - `<link rel="canonical">`
  - Article JSON-LD Structured Data (`schema.org/BlogPosting`)
- Generates `dist/sitemap.xml` and `dist/robots.txt` automatically.

### 2. Vercel Configuration (`vercel.json`)
- Create `vercel.json` with clean rewrite rules:
  - `/blogs/:slug` -> `/blogs/:slug/index.html` (serves the pre-rendered HTML with full OG tags)
  - `/portfolio/:slug` -> `/portfolio/:slug/index.html`
  - `/(.*)` -> `/index.html` (SPA fallback)
- Add security headers and immutable caching headers for `/assets/*`.

### 3. Client-Side Path Routing & Legacy Hash Redirects (`src/App.jsx`)
- Support direct path URLs (`/blogs/:slug`, `/portfolio/:slug`, `/admin`).
- Backward Compatibility: Detect legacy hash URLs (`/#blogs/slug`, `/#portfolio/slug`, `/#admin`) on load or hash change and silently replace the URL with the new path using `history.replaceState`.
- Handle HTML5 `pushState` on article select and modal close.
- Listen for browser `popstate` to support browser Back and Forward buttons seamlessly.
- Sync client-side `document.title` when opening/closing reader.

### 4. Canonical & Share URLs in `ContentModalReader.jsx`
- Update `canonicalUrl` from `${originUrl}/#blogs/${slug}` to `${originUrl}/blogs/${slug}` (and `/portfolio/${slug}`).
- Update Medium Story Import helper URL, LinkedIn Executive Summary copy, and Link Copy tool to use clean path URLs.

### 5. Package.json & Base HTML
- Update `package.json` build script to `"build": "vite build && node scripts/prerender.js"`.
- Update `index.html` with default fallback Open Graph tags.

## Verification Plan

### Automated Build & Generation Test
- Run `npm run build`.
- Verify that `dist/blogs/why-do-indian-corporates-borrow-in-foreign-currencies/index.html` is generated.
- Inspect the generated HTML file to verify that `og:title`, `og:image`, `og:description`, `og:url`, `twitter:card`, and `canonical` tags are accurately populated.
- Verify `dist/sitemap.xml` and `dist/robots.txt` exist and contain all routes.

### Manual Verification
- Start local preview / dev server.
- Test visiting `/blogs/why-do-indian-corporates-borrow-in-foreign-currencies` directly: verify modal reader opens immediately with proper title.
- Test visiting legacy URL `/#blogs/why-do-indian-corporates-borrow-in-foreign-currencies`: verify automatic URL transition to `/blogs/...` and reader opens.
- Test closing the reader: verify URL updates to `/#blogs` or `/`.
- Test browser back/forward buttons: verify smooth state sync.
