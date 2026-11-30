# Design: khiproteam.com — search-friendly, properly indexed, professionally finished

Date: 2026-11-30
Status: awaiting approval
Scope: `khiproteam.com` only (repo: khiproteam.github.io). Out of scope: khipro.khiproteam.com, khipropad.

## Intent

Google currently indexes only `/`. `/en/` was never crawled. Root causes are
small correctness bugs plus an empty GSC pipeline — not a redesign problem.
Goal: two healthy indexed pages, correct fonts and metadata, no AI-slop
regression, verified before completion.

## Goals

1. Google can discover, crawl, and index both pages (evidence from GSC, not assumptions).
2. Inter + Noto Serif Bengali actually render (CSP currently blocks them).
3. Per-locale meta description/title correct in SERPs.
4. Existing teal identity, URLs, content, and functionality preserved.
5. Page stays fast and accessible (Lighthouse-checked).

## Non-goals / anti-goals

- No URL changes, no new pages (sitemap stays 2 URLs).
- No mass-generated content, no keyword stuffing.
- No imported product-site content (FAQ etc.) — product sites rank for their
  own keywords; team site stays the brand hub.
- No framework swap, no rebuild.

## Constraints

- GitHub Pages serving (no custom HTTP headers); Cloudflare fronts the domain.
- Keep CSP strict; keep AI-crawler robots.txt policy as-is.
- Keep i18n JSON structure and check-links parity script passing.

## Problems found (investigation evidence)

1. **CSP blocks Google Fonts**: `style-src 'self' 'unsafe-inline'` while the
   stylesheet loads from fonts.googleapis.com → refused → fallback fonts.
2. **Meta description bug** (`Layout.astro:103`): always `previewDescription`
   (English), ignores per-locale `m.description`; bn text sits unused.
3. **og.png 680 KB** for 1200×630.
4. **GSC pipeline empty**: team sitemap never submitted; `/en/` unknown to Google.
5. **Content gaps**: dead `starOnGithub` + `stat*` keys; bn meta title has no
   keywords; en meta promises "localization projects" (mismatch); Nafi FB URL
   differs per locale (bn `facebook.com/nafee.enuf` is correct — user confirmed).
6. Khipro card lacks a repo link (github.com/khiproteam/khipro exists).

## Approaches considered

### Fonts (fixes #1)
- **A. Self-host via Fontsource (chosen)** — npm packages, bundled by Astro.
  Removes external dependency AND render-blocking third-party CSS; CSP stays
  `'self'`; works offline; GDPR-clean. Trade-off: slightly larger repo, font
  files ship with build (subset only the weights actually used).
- B. Add fonts.googleapis.com to CSP style-src + fonts.gstatic.com already in
  font-src. One-line fix, but keeps render-blocking external request and
  weakens CSP. Rejected.

### Stats row (content depth)
- **A. Build it with real GitHub data (chosen)** — user-requested. Verified
  2026-11-30 via `gh` API: 17 active repos, 10 unique contributors,
  4,701 commits, 30 stars. Strip shows: 17 open-source projects ·
  10 contributors · 4,700+ commits · 100% free forever. Baked as static
  values with `verified 2026-11-30` source comment; refresh quarterly.
  Build-time API fetch rejected (flaky builds).
- B. Delete dead keys. Cleaner, but page stays thin. Rejected unless user
  prefers minimal.

## Decided

- Nafi Facebook URL → `https://www.facebook.com/nafee.enuf` in both locales.
- bn meta title → keyworded Bengali title (brand + key product words); en meta
  drops the false "localization projects" claim; both keep honest descriptions.
- Meta description tag uses `m.description` per locale (bug fix); OG/Twitter
  stay English-only by design (existing decision, comment #1).
- Khipro card gets a GitHub repo link alongside the product-site link.
- Subsets: Inter latin; Noto Serif Bengali bengali subset; weights 400/500/600/700/800 only as used.
- og.png recompressed to target < 150 KB, no visual regression.

## Left to builder (my calls, flagged)

- Stat strip markup/styling details — follow existing Hero tokens, no new
  animation beyond existing hover conventions.
- Font loading: `font-display: swap` (Fontsource default), preload only the
  two primary woff2 files.
- GSC actions after deploy: submit sitemap (API available), request `/en/`
  indexing via GSC UI (needs user or browser handoff — API cannot request
  regular URLs).
- Legacy `khiproteam.github.io/khipro/` redirect via Cloudflare — user's
  dashboard, separate step, not blocking.

## Verification plan

- `npm run build` + `npm run check:links` clean.
- Serve `dist/`, browser check both locales: fonts render, no CSP console
  errors, theme toggle + mobile menu work.
- Lighthouse perf/a11y/SEO ≥ current baseline on both pages.
- Deploy → GSC: sitemap submitted, `/en/` requested; report evidence, never
  claim "indexed" without inspection result.
