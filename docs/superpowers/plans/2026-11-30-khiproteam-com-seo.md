# khiproteam.com Search-Ready Fixes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make khiproteam.com's two pages render with their real fonts, carry correct per-locale metadata, show real GitHub stats, and pass a clean build so the sitemap can be submitted to Google with confidence.

**Architecture:** Static Astro 7 + Tailwind 4 site (2 routes: bn `/`, en `/en/`), JSON i18n bundles, GitHub Pages deploy on push to `main`. All fixes are in-place edits; no URL, route, or framework changes.

**Tech Stack:** Astro 7, Tailwind CSS 4, @fontsource-variable/* (new), ffmpeg (og.png), GitHub Actions deploy.

**Spec:** `docs/superpowers/specs/2026-11-30-khiproteam-com-seo-design.md`

## Global Constraints

- Site URL stays `https://khiproteam.com`; sitemap stays 2 URLs.
- CSP meta stays strict; only removal allowed (no new allowlist entries except none needed).
- robots.txt AI-crawler policy untouched.
- OG/Twitter preview text stays English-only by design (existing decision, comment `#1` in Layout.astro).
- No keyword stuffing: meta edits are minimal honest rewrites, not additions.
- i18n: bn page uses Bengali numerals where existing content does (`২৬-key` chips precedent).

## Review Focus

1. **No external font remnants** — after Task 1, dist must contain zero `fonts.googleapis.com` / `fonts.gstatic.com` references and CSP `font-src` must not need them. Test: grep dist (Task 1 step 6).
2. **Bengali glyphs from variable font** — Noto Serif Bengali Variable must render conjuncts (ক্ষিপ্র) and 800-weight hero. Test: browser screenshot bn page (Task 6).
3. **bn/en link parity** — adding Khipro GitHub link to only one locale would fail `check:links`. Test: Task 4 step 3.
4. **og.png still a valid progressive-safe PNG** after palette reduction — link previews must not break. Test: file type + size + visual compare (Task 5).
5. **Stat values honest** — 17 / 10 / 4,700+ / 100% match verified GitHub data; bn numerals match bn chips precedent. Test: grep dist both locales (Task 3).

---

### Task 0: Commit pending design polish

The worktree has uncommitted user changes (card accent soft opacity 0.08→0.14, `--color-bg`/`--color-bg-alt` swap, theme-color `#f5fdfb`→`#ffffff`) plus the untracked design doc. Commit them as their own commit so subsequent task commits stay clean.

**Files:**
- Modify (commit only): `src/components/Projects.astro`, `src/layouts/Layout.astro`, `src/styles/app.css`, `docs/superpowers/specs/2026-11-30-khiproteam-com-seo-design.md`

- [ ] **Step 1: Verify diff matches expectation** — `git diff` shows exactly the three polish changes described above, nothing else.
- [ ] **Step 2: Commit**

```bash
git add -A
git commit -m "polish: card accent soft backgrounds, white page bg, docs"
```

### Task 1: Self-host fonts (Fontsource variable)

**Files:**
- Modify: `package.json` (via npm install)
- Modify: `src/layouts/Layout.astro` (frontmatter imports; remove 3 Google Fonts `<link>` lines 145-148; CSP line 90)
- Modify: `src/styles/app.css` (font tokens lines 52-54)

**Interfaces:**
- Produces: font-family names `'Inter Variable'` and `'Noto Serif Bengali Variable'` consumed by `app.css` tokens; no other file touches fonts.

- [ ] **Step 1: Install packages**

```bash
npm install @fontsource-variable/inter @fontsource-variable/noto-serif-bengali
```

- [ ] **Step 2: Layout.astro frontmatter — add imports**

```astro
import '@fontsource-variable/inter';
import '@fontsource-variable/noto-serif-bengali';
```

- [ ] **Step 3: Layout.astro — remove the two `preconnect` links and the Google Fonts `<link rel="stylesheet">` (the `<!-- Google Fonts -->` block)**

- [ ] **Step 4: Layout.astro CSP — drop `https://fonts.gstatic.com` from `font-src`** (result: `font-src 'self'`)

- [ ] **Step 5: app.css — update tokens**

```css
--font-heading: 'Inter Variable', 'Noto Serif Bengali Variable', serif;
--font-body: 'Inter Variable', 'Noto Serif Bengali Variable', serif;
--font-bengali: 'Noto Serif Bengali Variable', serif;
```

- [ ] **Step 6: Verify** — `npm run build`, then:

```bash
grep -ri "fonts.googleapis\|fonts.gstatic" dist/ | wc -l   # expect 0
ls dist/_astro/*.woff2 | head; du -sh dist/_astro
```
Expected: 0 grep hits; woff2 files present (latin + bengali subsets), total font weight well under the removed ~2 external requests.

- [ ] **Step 7: Commit** — `git add -A && git commit -m "perf: self-host Inter + Noto Serif Bengali variable fonts (CSP-safe)"`

### Task 2: Per-locale meta description + honest titles

**Files:**
- Modify: `src/layouts/Layout.astro:103`
- Modify: `src/i18n/bn/meta.json` (title)
- Modify: `src/i18n/en/meta.json` (description)

**Interfaces:**
- Consumes: `m.description` already exists in both meta.json files.
- Produces: none downstream.

- [ ] **Step 1: Layout.astro line 103** — change `content={previewDescription}` to `content={description}` for `<meta name="description">` only. OG/Twitter block keeps `previewDescription`.

- [ ] **Step 2: bn/meta.json title** → `"ক্ষিপ্রটিম — বাংলা কিবোর্ড লেআউট ও বাংলা টাইপিং টুলস"` (brand + product keywords, honest).

- [ ] **Step 3: en/meta.json description** → `"KhiproTeam — open-source Bengali computing tools: the Khipro compositional keyboard layout, Shörolipi romanization, and more projects for the Bengali language."` (drops false "localization projects" claim; keeps factual product names).

- [ ] **Step 4: Verify** — `npm run build`, then `grep -o '<meta name="description" content="[^"]*"' dist/index.html dist/en/index.html` — bn page shows Bengali description, en page English. `<title>` greps show new bn title.

- [ ] **Step 5: Commit** — `git commit -am "seo: per-locale meta description, keyworded bn title, honest en description"`

### Task 3: Hero stat strip with real GitHub data

**Files:**
- Modify: `src/i18n/bn/hero.json`, `src/i18n/en/hero.json` (remove `starOnGithub`; replace 4 `stat*` label keys with `stats` array)
- Modify: `src/components/Hero.astro` (stat strip markup below CTAs)

**Interfaces:**
- Produces: `h.stats` — array of `{ value: string, label: string }`, iterated in Hero.astro.

Exact values (verified 2026-11-30 via `gh api graphql` commits + REST contributors, bots excluded):

| key | en | bn |
|---|---|---|
| 1 | `17` / `Open-source projects` | `১৭` / `ওপেন সোর্স প্রজেক্ট` |
| 2 | `10` / `Contributors` | `১০` / `অবদানকারী` |
| 3 | `4,700+` / `Commits` | `৪,৭০০+` / `কমিট` |
| 4 | `100%` / `Free forever` | `১০০%` / `আজীবন ফ্রি` |

- [ ] **Step 1: Update both hero.json** — drop `starOnGithub` and `statTools`/`statContributors`/`statFree`/`statPlatforms`; add `stats` array with the exact values above.
- [ ] **Step 2: Hero.astro** — add stat strip after the CTA `<div>`, inside `relative z-10`:

```astro
<!-- stats: real values verified 2026-11-30 via gh api (repos/contributors/commits); refresh quarterly -->
<dl class="mt-12 flex flex-wrap justify-center gap-x-10 gap-y-4">
  {h.stats.map((s) => (
    <div class="text-center">
      <dt class="order-2 text-[13px] text-text-3">{s.label}</dt>
      <dd class="font-heading text-2xl font-bold text-teal">{s.value}</dd>
    </div>
  ))}
</dl>
```
(Static markup, existing tokens, no new animation — builder may adjust spacing classes only.)

- [ ] **Step 3: Verify** — `npm run build && npm run check:links`; grep dist both locales for `17`/`১৭` and `4,700+`/`৪,৭০০+`.

- [ ] **Step 4: Commit** — `git commit -am "content: hero stat strip with verified GitHub org numbers"`

### Task 4: Content fixes (Facebook URL, Khipro repo link)

**Files:**
- Modify: `src/i18n/en/team.json` (nafee.socials Facebook href)
- Modify: `src/i18n/en/projects.json` + `src/i18n/bn/projects.json` (khipro.links append)

- [ ] **Step 1: en/team.json** Nafi Facebook → `https://www.facebook.com/nafee.enuf` (bn already correct — user confirmed).
- [ ] **Step 2: khipro.links** append, both locales:

```json
{ "href": "https://github.com/khiproteam/khipro", "label": "GitHub", "icon": "github" }
```
(en: label `GitHub`; bn: label `GitHub` — repo name is Latin, matching existing bn usage of `GitHub` labels.)

- [ ] **Step 3: Verify** — `npm run check:links` passes (bn/en href parity), `npm run build` clean.

- [ ] **Step 4: Commit** — `git commit -am "content: correct Nafi Facebook URL, link Khipro repo on project card"`

### Task 5: og.png recompression

**Files:**
- Modify: `public/img/og.png` (680 KB → target < 150 KB, same 1200×630)

**Interfaces:** none downstream (path unchanged, Layout.astro untouched).

- [ ] **Step 1: Generate palette-optimized PNG**

```bash
cd public/img
ffmpeg -i og.png -vf "palettegen=max_colors=256" /tmp/opencode/pal.png
ffmpeg -i og.png -i /tmp/opencode/pal.png -lavfi "paletteuse=dither=bayer:bayer_scale=3" /tmp/opencode/og-new.png
ls -la og.png /tmp/opencode/og-new.png
```
If > 150 KB, retry with `max_colors=128`. Replace og.png only when ≤ 150 KB.
- [ ] **Step 2: Verify** — `file og.png` reports PNG 1200x630; open side-by-side (screenshot compare or browser) — banding acceptable on flat teal background, glyph art intact.
- [ ] **Step 3: Commit** — `git commit -am "perf: recompress og.png 680KB -> <150KB"`

### Task 6: Full build + local verification

**Files:** none (verification only)

- [ ] **Step 1:** `npm run build && npm run check:links` — both clean.
- [ ] **Step 2:** `npx astro preview` + browser (browse tools; retry if relay reconnects):
  - bn `/`: fonts render (screenshot shows Inter + Bengali conjuncts at 800 weight), no CSP console errors, theme toggle cycles, mobile menu opens.
  - en `/en/`: same checks.
  - Console via browse_console: zero CSP refusals.
  - If browser still disconnected: curl checks (200s, meta, woff2 URL fetch 200) + note browser check as follow-up before push.
- [ ] **Step 3: Perf spot-check** — `du -sh dist`, count dist requests for home page (network capture if browser available); page weight should be ≤ prior (fonts now local but subset, og.png −530 KB, no external CSS).
- [ ] **Step 4: Report baseline numbers** (page weight before/after, font total, request count) in the final summary.

### Task 7: Push (deploy) + GSC submission

**Files:** none. **Push to `main` triggers production deploy — ask user before pushing.**

- [ ] **Step 1:** Confirm with user, then `git push origin main`; watch `gh run watch` until Actions deploy succeeds.
- [ ] **Step 2: Live checks** — `curl -s https://khiproteam.com/ | grep -c 'Inter Variable'`; woff2 URL 200; `/en/` meta description English; og.png content-length < 150 KB.
- [ ] **Step 3: GSC sitemap submit** — `gsc_gsc_submit_sitemap` for `sc-domain:khiproteam.com`, sitemap `https://khiproteam.com/sitemap.xml`.
- [ ] **Step 4: `/en/` indexing request** — needs GSC UI (API can't request regular URLs): browse_handoff to user with URL Inspection → Request Indexing for `https://khiproteam.com/en/`.
- [ ] **Step 5: Report evidence** — sitemap submission response, live-check outputs. Never claim "indexed" without a later `gsc_gsc_inspect_urls` verdict.
