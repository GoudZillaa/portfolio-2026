# Portfolio Audit — Abhay Goud

**Repository:** https://github.com/GoudZillaa/portfolio-2026  
**Branch inspected:** `main` (tracks `origin/main`)  
**Remote:** https://github.com/GoudZillaa/portfolio-2026.git  
**Intended production URL (per owner brief):** https://abhay-2026.vercel.app/  
**GitHub About link currently points to:** https://portfolio-2026-lake-pi.vercel.app/ (serves a different person — Amrit Raj — per brief)  
**Audit status:** Phase 0 complete. No source code, domain, deployment, or production settings were modified.

---

## 1. Confirmed architecture and build commands

**Architecture:** Vite 5 + React 18 + TypeScript. **NOT Next.js.**

Evidence:
- `package.json` scripts: `dev` (`vite`), `build` (`vite build`), `preview` (`vite preview`), `lint` (`eslint .`), `test` (`vitest run`), `test:watch` (`vitest`).
- Dependencies include `vite`, `@vitejs/plugin-react-swc`, React 18, React Router DOM, Tailwind CSS, Vitest.
- `src/main.tsx` mounts the app with `createRoot(document.getElementById("root")!)`.
- `src/App.tsx` uses `BrowserRouter`, `Routes`, `Route`. Single visible route `/` (`src/pages/Index.tsx`) plus a catch-all `*` route (`src/pages/NotFound.tsx`).
- `vercel.json` rewrites `/api/(.*)` → `/api/$1`, then all other paths → `/index.html` (standard SPA fallback).
- `index.html` boots `/src/main.tsx` into `<div id="root"></div>`.

**Build commands (existing, unchanged):**
| Command | Purpose |
|---|---|
| `npm run dev` | Start Vite dev server (port 8080) |
| `npm run build` | Vite production build |
| `npm run preview` | Preview production build locally |
| `npm run lint` | ESLint |
| `npm run test` | Vitest run (1 trivial test) |

**Lockfiles:** both `package-lock.json` and `bun.lock` are present (npm and bun both referenced). `.env` exists locally but is gitignored; the last commit message is "Remove env file from repository". **Do not read or commit `.env`.**

**Notable stack:** framer-motion, lenis (smooth scroll), shadcn-ui/Radix, Tailwind, `@tanstack/react-query`, nodemailer (API route), `ogl` (WebGL shader used by `Aurora` in TestHero), Google Fonts + Fontshare (external font requests), unsplash.com images (used in `ProjectsSwiper`).

---

## 2. Existing SEO state

### Metadata (`index.html`, lines 1–24)
Present:
- `<title>Abhay Goud | Full-Stack Developer</title>`
- `<meta name="description">` — mentions React.js, Next.js, Laravel, developer tools, Mumbai, India
- `<meta name="author" content="Abhay Goud">`
- Open Graph: `og:title`, `og:description`, `og:type=website`, `og:image=https://abhay-2026.vercel.app/preview.png`, `og:url=https://abhay-2026.vercel.app/`
- Twitter: `twitter:card=summary_large_image`, `twitter:title`, `twitter:description`, `twitter:image=https://abhay-2026.vercel.app/preview.png`
- Favicon: `rel="icon" type="image/png" href="/11.png"` (`/11.png` exists)

Missing:
- `link rel="canonical"` — **absent**
- `og:site_name` — absent
- `locale` — absent
- `theme-color` — absent
- `robots` meta tag — absent
- No `meta name="googlebot"` / indexing directive

### robots.txt (`public/robots.txt`)
Exists. Allows Googlebot, Bingbot, Twitterbot, facebookexternalhit, and `*` to `/`. **No sitemap directive** and `sitemap.xml` does not exist.

### sitemap.xml
**Missing.** Not present in `public/`.

### Canonical host consistency
`og:url` and Twitter image point to `https://abhay-2026.vercel.app/`, but the correct production host is **unconfirmed** (see Section 7). No canonical link exists. JSON-LD: none present.

### Structured data
**None present.** No JSON-LD `Person`/`WebSite`.

### Indexable content
The app is a client-rendered React SPA. `src/pages/Index.tsx` lazy-loads (`React.lazy`) Skills, Experience, Projects, About, ContactCTA, Footer below a `Suspense` boundary. Critical copy exists in `TestHero` (rendered immediately) but section body content is loaded client-side. Crawler rendering must be verified (see Section 3).

---

## 3. Route / rendering / indexability risks

| Risk | Detail |
|---|---|
| SPA single-route | Only `/` and catch-all `*` exist. All section navigation (`#skills`, `#experience`, etc.) is in-page anchor scrolling, not distinct URLs. No dedicated project/case-study/article routes yet. |
| Catch-all 404 | `NotFound.tsx` is client-side only; Vercel serves `/index.html` for unmatched paths, so a 404 returns 200 with the SPA shell (soft 404 risk) unless Vercel handles it. Verify production 404 behavior. |
| Lazy-loaded body content | Sections below hero are `React.lazy`. Not in initial HTML. Must verify Googlebot rendered HTML contains key copy (use Search Console URL Inspection + rendered-HTML test). |
| No prerendering | No static/prerender step configured in Vite. If crawler rendering is unreliable, evaluate a Vite-compatible prerenderer for `/` before adding packages. Do **not** migrate to Next.js. |
| `preview.png` missing | `og:image`/`twitter:image` point to `https://abhay-2026.vercel.app/preview.png`, but `public/preview.png` does **not exist**. Broken social preview. |
| External assets | Google Fonts (`fonts.googleapis.com`), Fontshare (`api.fontshare.com`), unsplash.com images (in `ProjectsSwiper`) — external requests affect privacy, performance, and uptime; not SEO-critical but worth auditing. |

---

## 4. Accessibility and performance risks

- **Heading structure:** Section headings (`tech_stack`, `experience`, `projects`, `about`, `get_in_touch`) are lowercase code-comment style (`<h2>`), visually styled. One clear H1 describing role/value should be confirmed/improved (hero currently shows name + "full-stack developer crafting scalable frontends & robust backends").
- **Alt text:** `ProjectsSwiper` uses `motion.img alt={project.title}` (ok). `ImpactHero`/`TestHero` use decorative SVG icons without `aria-hidden`. `Navbar` logo is `<AG />` text. Project cards render no images (gradient cards only). Need meaningful alt for informative images, empty `alt`/`aria-hidden` for decorative.
- **Contact form:** Labels present, `required` on inputs, success/error states via `sonner`/`status`. Accessible names for icon-only buttons should be verified (ThemeToggle has `aria-label="Toggle theme"`; scroll buttons have `aria-label`).
- **Reduced motion:** `index.css` defines `html { scroll-behavior: smooth }` unconditionally (no `prefers-reduced-motion` guard). framer-motion animations present; reduced-motion handling should be audited.
- **Performance:** `ogl` WebGL shader + `lenis` smooth-scroll + framer-motion on the hero; `aurora-text`/`orbiting-circles`. Web fonts loaded from external origins. Measure LCP/INP/CLS before optimizing (plan: do not chase Lighthouse score).
- **Working tree dirty:** 6 modified-but-uncommitted files (`ExperienceSection.tsx`, `ProjectsSection.tsx`, `ProjectsSectionNew.tsx`, `ProjectsSwiper.tsx`, `index.css`, `Index.tsx`). Build/lint/test should be run on a clean tree to avoid auditing uncommitted changes.

---

## 5. Content credibility gaps

- **Positioning / hero value prop:** Hero does not state what Abhay builds, who he can help, or a clear primary CTA within the first screen. Lead with a verified value proposition (draft in plan Section 4 requires owner sign-off).
- **Projects:** Three project lists are inconsistent (9 / 6 / 6 items). Several featured items have **no live link** (VP Group Global, Offices N More). `Share to Save` contains a `// Placeholder github link` comment — placeholder links must not ship to production. External demo links unverified (Section 6).
- **Skills:** ~22 technologies presented with equal weight (JavaScript, PHP, TypeScript, HTML5, CSS3, React.js, Next.js, Tailwind, Bootstrap, MUI, Laravel, Node.js, Express.js, CodeIgniter, WordPress, MongoDB, MySQL, Git, GitHub, npm, VS Code, Figma). Needs curation to current/strongest skills backed by real work; confirm with owner.
- **About:** States "Mumbai, India" and "B.Sc. in Information Technology from Patkar Varde College" (2024), three FreeCodeCamp certifications, a 6-month internship at Ace360Degree, and freelance self-employment. **Location and education claims need owner confirmation before public display.**
- **Experience:** Internship at Ace360Degree and "Freelance Web Developer / Self-Employed" are listed without client names or verifiable outcomes (appropriate — no invented metrics).
- **Contact:** Email and a WhatsApp phone number are hardcoded/displayed in `ContactCTA.tsx`, `ContactSection.tsx`, `HeroSection.tsx`, and `api/contact.js`. These are intentionally displayed by the owner but should be confirmed; **personal contact values are not reproduced in this audit per policy.**
- **Social proof:** No testimonials, client logos, or measurable outcomes present (permission needed before adding).
- **Resume:** `public/resume.pdf` exists; currency and PII safety not verified (confirm with owner).

---

## 6. Broken / stale links and assets (to verify)

**Missing asset:**
- `public/preview.png` — referenced by `og:image` and `twitter:image` in `index.html`. **Broken social preview.**

**Unverified external demo/source links:**
- `https://ai-course-amber.vercel.app/` (AI Course Builder)
- `https://vignan-mu.vercel.app/` (Vignan Electronics)
- `https://smartospheresolutions.com` (Smartosphere)
- `https://motiparadise.vercel.app/` (Moti Paradise)
- `https://glxaspire.in` (GLX Aspire — appears only in `ProjectsSection.otherProjects`)
- `https://sportskonnect.in` (SportsKonnect — appears only in `ProjectsSection.otherProjects` and `ProjectsSwiper`)
- `https://yt-clone-frontend-xi.vercel.app/` (Youtube Clone — appears only in `ProjectsSection.otherProjects`)
- GitHub: `https://github.com/GoudZillaa/share-to-save` (marked placeholder in source), `https://github.com/GoudZillaa/notion-context`, `https://github.com/GoudZillaa/form-pilot`, `https://github.com/GoudZillaa` (profile)

**Missing:**
- `public/sitemap.xml`

**Action:** Verify every live demo, source repository, and technology label with the owner; remove or fix placeholder/broken links before production.

---

## 7. Deployment / domain questions requiring Abhay's confirmation (do not change settings)

**CRITICAL — domain unconfirmed.**
1. Which is the intended production URL: `https://abhay-2026.vercel.app/` or another domain?
2. GitHub About currently links to `https://portfolio-2026-lake-pi.vercel.app/`, which renders a different person (Amrit Raj). Confirm which domain actually serves this repository/build and Abhay's content; confirm no other person's content is served at a domain intended to represent Abhay.
3. `abhay-2026.vercel.app` returned the Abhay title but no readable page content to the inspection tool (per brief) — investigate deployment/project mapping.
4. Decide `www` or non-www (likely non-www for a Vercel subdomain). Confirm HTTPS.
5. Update GitHub repository About link only after owner confirms the correct public URL.

**Other confirmations needed:**
6. Location: is "Mumbai, India" appropriate to show publicly?
7. Education/internship claims (Patkar Varde College, Ace360Degree, FreeCodeCamp certs) — verify accuracy.
8. Contact: confirm email/WhatsApp display is intended; verify `/api/contact` works end-to-end in a safe environment; add fallback contact if API fails.
9. Resume PDF: confirm current and safe to publish (no unwanted personal information).
10. Project ownership: which projects are client vs internship vs personal; what may be shown publicly; which live demos are still live.

I cannot inspect the Vercel project/dashboard without owner credentials. Domain investigation is an owner-led action. No domain/DNS/Vercel settings will be changed automatically.

---

## 8. Prioritized issue list

### P0 — Blocker (resolve before any SEO/deployment change)
1. **Canonical domain unconfirmed.** GitHub About points to a URL serving a different person. Confirm production host before adding canonical URL, sitemap, og:url, JSON-LD, or Search Console property.
2. **`public/preview.png` missing** — broken `og:image`/`twitter:image` (`https://abhay-2026.vercel.app/preview.png`).
3. **Working tree dirty** — 6 uncommitted modified files. Run lint/test/build on a clean tree; do not base changes on uncommitted work.
4. **Placeholder link in production** — `Share to Save` has `// Placeholder github link` comment.

### P1 — High (Phase 1 technical SEO)
5. Add `public/sitemap.xml` with canonical HTTPS URL(s); add sitemap directive to `robots.txt`.
6. Add `link rel="canonical"` and `meta robots` to `index.html` (after domain confirmation).
7. Fix/replace `og:image` and `twitter:image`; add `og:site_name` and consistent Twitter metadata.
8. Refine title/description (client-oriented, no keyword stuffing); draft requires owner review.
9. Add verified JSON-LD `Person` + `WebSite` (facts visible on site only; no invented ratings/reviews/employment).
10. Verify external project links; remove or fix broken/placeholder links.
11. Verify contact form end-to-end; ensure fallback contact method.
12. Confirm no accidental `noindex` on production; noindex policy for preview deployments.

### P2 — Medium (Phase 2 conversion + project proof)
13. Semantic heading audit: one clear H1, logical H2/H3 hierarchy; actual headings over styled divs.
14. Image alt-text audit (informative vs decorative).
15. Curate strongest 3–5 projects; improve descriptions with owner-confirmed facts; consistent proof structure.
16. Accessibility: keyboard focus, `prefers-reduced-motion`, `scroll-behavior` guard, contrast.
17. Contact form labels/validation/success-error accessibility; fallback contact.
18. Skills curation — present current/strongest technologies, not equal weight.
19. About/location confirmation; resume PDF verification.

### P3 — Later (Phase 3–4 content + measurement)
20. Dedicated case-study pages (`/work/<slug>`) only when unique material exists.
21. Services / "Work with me" page only if offer confirmed.
22. Technical writing cadence (one article per 4–6 weeks, real experience only).
23. Evaluate Vite-compatible prerendering if crawler rendering is unreliable.
24. Baseline report (`docs/SEO_BASELINE.md`), KPI dashboard, competitor tracker (`docs/COMPETITOR_TRACKER.md`).
25. Google Search Console setup (owner action) and sitemap submission.

---

## Next steps (per plan)
- **Stop here (Phase 0)** — no source changes made.
- Present this audit to Abhay; obtain confirmation on domain (Section 7) and factual content (location, education, projects, contact, resume).
- After approval, proceed to Phase 1 (technical SEO) using the confirmed Vite/React architecture and owner-approved canonical URL.
- Run `npm run lint`, `npm run test`, `npm run build` after each change and report failures.
