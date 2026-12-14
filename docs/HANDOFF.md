# Pickleball Review Hub — Handoff Document

## Project Overview

**Domain:** `https://pickleballreviewer.com`
**Type:** Static pickleball paddle review site — verified reviews, lab data, YouTube videos
**Hosting:** Vercel (auto-deploy from `main` branch)
**Repo:** `https://github.com/dartman10/pickleballreviewer.git`
**Location:** `/Users/7p/myFiles/brainstormer/pickleball-review-hub/`
**Purpose:** Single-source-of-truth directory of pickleball paddle reviews from 3 verified sources

---

## Project Structure

```
pickleball-review-hub/
├── data/
│   └── paddles.json          ← Master dataset (31 paddles, sorted by latest review date)
├── build.py                   ← Main build script (generates ALL HTML from paddles.json)
├── index.html                 ← Homepage template (static, copied to output/)
├── css/style.css              ← All styling
├── js/app.js                  ← Homepage JS (search/filter + renders paddles from JSON)
├── legal/                     ← privacy.html, affiliate-disclosure.html, robots.txt, 404.html
├── scripts/
│   ├── gen-categories-index.py   ← Generates categories/index.html
│   ├── gen-best-of-index.py      ← Generates best-of/index.html
│   ├── gen-guide-index.py        ← Generates guides/index.html
│   ├── gen-reviewer-index.py     ← Generates reviewers/index.html
│   ├── gen-sitemap.py            ← Generates sitemap.xml
│   ├── gen-categories.py         ← (if exists)
│   └── gen-guides.py             ← (if exists)
├── plans/
│   ├── build-plan.md             ← Master project plan (tracks completed/pending)
│   ├── week1-tasks.md            ← Week 1 tasks
│   ├── project-reference.md      ← Reference doc
│   └── project-reference-old.md  ← Old version
├── docs/
│   ├── add-paddle-review-workflow.md   ← How to add a new paddle
│   ├── brand-websites.md                 ← Brand URLs and data sources
│   ├── dns-settings.md                   ← DNS/domain configuration
│   └── add-paddle-review.md              ← Paddle review workflow
├── output/                        ← Generated HTML (git-committed, auto-deployed to Vercel)
│   ├── index.html                 ← Homepage
│   ├── sitemap.xml
│   ├── data/paddles.json          ← Copied from data/
│   ├── pages/paddles/             ← 31 paddle detail pages
│   ├── pages/categories/          ← 11 category pages (incl. latest-releases.html)
│   ├── pages/best-of/             ← 5 Best Of ranking pages
│   ├── pages/guides/              ← 6 guide pages
│   ├── reviewers/                 ← 5 reviewer directory pages
│   └── compare.html               ← Paddle comparison page
└── .git/                          ← Git repo
```

---

## The "Verified-Only" Rule (CRITICAL)

Only 3 sources are approved for adding reviews:

1. **Pickleball Studio** (Chris Olson) — https://pickleballstudio.com/
   - Independent testing, 400+ paddles tested since 2021
   - YouTube: 33K+ subs
   - Review format: Written review page + YouTube video

2. **JohnKew Pickleball** (John Kew) — https://www.johnkewpickleball.com/
   - Lab-tested data: KewCOR firepower, spin RPM, swing weight, twist weight
   - YouTube: 14.7K+ subs
   - Review format: Written review page + YouTube video

3. **The Kitchen Pickleball** — https://thekitchenpickle.com/
   - Expert team testing
   - YouTube: Expert review team
   - Review format: Written review + YouTube video

**NEVER use** auto-generated YouTube captions or unofficial sources.
**NEVER add** reviews from Pickleball Effect (not verified).

---

## Current Dataset State (31 Paddles)

**Sorted by:** Most recent YouTube/video review date (newest first)

### By Category
| Category | Count |
|----------|-------|
| Power | 29 |
| Control | 2 |

### By Shape
| Shape | Count |
|-------|-------|
| Elongated | 18 |
| Hybrid | 11 |
| Widebody | 2 |

### By Foam Type
| Foam | Count |
|------|-------|
| EPP | 12 |
| MPP | 8 |
| Honeycomb | 7 |
| EVA | 3 |
| PP | 1 |

### By Brand
11six24, Adidas, Bread & Butter, CRBN, Engage, Enhance, Gearbox, Holbrook, Honolulu Pickleball, Luzz, Pakle, RPM, Ronbus, Selkirk, Six Zero, Spartus, Vatic Pro, Volair

### Review Count Summary
- **57** written reviews total
- **69** YouTube videos total
- Average ~1.8 reviews per paddle (varies by paddle)

---

## What's Been Completed (VERIFIED LIVE)

### Paddles
- **31 paddles** in dataset, sorted by latest review date (newest first)
- **Latest Releases category** — 16 paddles reviewed in 2026, auto-generated
- All paddles have: name, brand, category, shape, foam_type, price_range, description, measured_specs, youtube_videos, written_reviews, consensus_topics, best_for, tags, retailers

### Pages (64 HTML files)
| Page Type | Count | Notes |
|-----------|-------|-------|
| Paddle detail pages | 31 | Each with name, specs, reviews, videos, retailers, related cards, share buttons |
| Category pages | 11 | power, elongated, widebody, hybrid, MPP, EPP, honeycomb, EVA, budget, latest-releases, pp |
| Best Of pages | 5 | best-power, best-budget, best-spin, best-value, index |
| Guide pages | 6 | how-to-choose, mpp-vs-epp, budget-under-120, elongated-vs-widebody, spin-rankings, index |
| Reviewer pages | 5 | pickleball-studio, john-kew, the-kitchen, pickleball-effect, index |
| Home/other | 6 | index.html, compare.html, sitemap.xml, privacy.html, affiliate-disclosure.html, 404.html |

### Features Added
- **Share buttons** on paddle pages — Twitter/X, Reddit, Copy Link (with clipboard API)
- **Related paddle cards** on paddle pages — auto-generated from brand+category matching
- **Best Of callouts** on category pages — "🏆 Best in this Category" links to Best Of rankings
- **Latest Releases category** — 16 newest paddles (2026 reviews), with nav link and sitemap entry
- **Sorted by date** — paddles.json sorted by most recent review date (newest first)
- **Verified reviews** — All reviews sourced from Pickleball Studio, JohnKew, or The Kitchen
- **JSON-LD BreadcrumbList** on paddle pages
- **GA4 tracking** on all pages (G-6EL1LX9CG6)

### DNS/Domain
- **Bare domain** (`pickleballreviewer.com`): A record → `216.198.79.1` (Vercel)
- **www** (`www.pickleballreviewer.com`): CNAME → `7f354a77b0bdb3df.vercel-dns-017.com.`
- Both return HTTP 200, SSL working
- Bare domain redirects to www (Vercel default)
- DNS settings documented at `docs/dns-settings.md`

---

## Pending Items (From build-plan.md)

### Week 6: Launch Tasks
1. **Submit sitemap to Google Search Console** — Need GA4 property setup first (G-6EL1LX9CG6 already on site)
2. **Submit sitemap to Bing Webmaster Tools** — Quick setup
3. **Share in pickleball communities** — Reddit, FB groups, Discord
4. **Monitor analytics** for first 2 weeks
5. **Fix broken links or 404s** — Pre-existing: `compare.html` returns 404 (Vercel routing differs), `reviewers/chris-olson.html` not in sitemap
6. **Add 2–3 more paddles** from trending searches
7. **Write first follow-up guide** — "Paddle Weight Guide" or "Fiberglass vs Graphite Face"

### Enhancement Opportunities
1. **Authority paddles** — Add control/all-court paddles (dataset is 29/31 power). Add: Spartus P1 Control, Vatic Pro Saga, Honolulu J2FC+
2. **Add more reviews** to single-review paddles — Many paddles still have only 1 verified review
3. **Schema.org AggregateRating** — Would enable star ratings in Google search, but requires numeric star ratings from sources (we have none)
4. **Dynamic OG images** — Current og-image.png is static; dynamic images with paddle name would look better on social share

---

## Build System

### Running the Build
```bash
cd /Users/7p/myFiles/brainstormer/pickleball-review-hub
python3 build.py
```

### What build.py Does
1. Loads `data/paddles.json` (31 paddles)
2. Generates **31 paddle detail pages** (`output/pages/paddles/*.html`)
3. Generates **11 category pages** (`output/pages/categories/*.html`) — including latest-releases.html
4. Generates **5 Best Of ranking pages** (`output/pages/best-of/*.html`)
5. Generates **6 guide pages** (`output/pages/guides/*.html`)
6. Generates **5 reviewer pages** (`output/reviewers/*.html`)
7. Generates **sitemap.xml** (57 URLs)
8. Copies **static files** (index.html, legal pages, compare.html)
9. Copies **data/paddles.json** to output/

### Running Scripts
Category index, Best Of index, guide index, reviewer index, and sitemap are generated by separate scripts:
```bash
python3 scripts/gen-categories-index.py
python3 scripts/gen-best-of-index.py
python3 scripts/gen-guide-index.py
python3 scripts/gen-reviewer-index.py
python3 scripts/gen-sitemap.py
```

### Deploy
```bash
git add -A && git commit -m "your message" && git push
```
Vercel auto-deploys on push to `main`. Wait ~60s for full deploy.

---

## Data Schema (paddles.json)

Each paddle entry:
```json
{
  "id": "selkirk-boomstik-elongated",
  "name": "Selkirk Boomstik Elongated",
  "brand": "Selkirk",
  "category": "power",
  "shape": "elongated",
  "foam_type": "EPP",
  "price_range": "$333",
  "price_min": 333,
  "price_max": 333,
  "description": "...",
  "specs_source": "https://pickleballstudio.com/paddles/boomstik-elongated",
  "measured_specs": {
    "swing_weight": 118.0,
    "twist_weight": 6.81,
    "spin_rpm": 2306,
    "balance_point": "243 mm",
    "static_weight": "8.2 oz",
    "grip_size": "4.25\"",
    "shape_dims": "16.5\" x 7.5\"",
    "handle_length": "5.8\""
  },
  "spin_rpm": 2306,
  "swing_weight": 118.0,
  "twist_weight": 6.81,
  "spin_durability": 3,
  "youtube_videos": [...],
  "written_reviews": [...],
  "consensus_topics": [...],
  "best_for": [...],
  "tags": [...],
  "retailers": [...]
}
```

---

## DNS & Domain Settings

**Provider:** Namecheap
**Domain:** `pickleballreviewer.com`
**DNS Location:** Namecheap Dashboard → Domain List → `pickleballreviewer.com` → Advanced DNS

### Records
| Type | Host | Value | TTL | Hidden Proxy |
|------|------|-------|-----|:---:|
| **A Record** | `@` | `216.198.79.1` | Automatic | **OFF** |
| **CNAME Record** | `www` | `7f354a77b0bdb3df.vercel-dns-017.com.` | Automatic | **OFF** |

### Critical
- **Hidden Proxy MUST be OFF** for both records — Namecheap proxy breaks Vercel SSL
- CNAME needs trailing dot
- Delete old `@`/`www` records before adding
- Propagation: 5–30 min

### Troubleshooting
- **www returns 000 or SSL error** → CNAME points to wrong IP, or Hidden Proxy ON
- **Bare domain returns 000** → A record points to non-Vercel IP
- **Vercel says "DNS verification failed"** → Wait 30 min after adding records

---

## Key Decisions & Pitfalls

1. **Never use auto-generated YouTube captions** — Use creator websites (written reviews) and YouTube Data API metadata only
2. **Hidden Proxy = OFF** — Always OFF for both records
3. **Pickleball Effect is NOT verified** — Do not add reviews from Pickleball Effect
4. **Lux/Luzz naming** — "Lux Inferno" is a typo for "Luzz Pro 4 Inferno". Brand is Luzz (luzzpickleball.com). Luzz Pro 4 Inferno and Luzz Inferno2 M1 are separate paddles.
5. **compare.html returns 404** — Pre-existing issue. File exists in output/ but Vercel routing differs. Not caused by our changes.
6. **reviewers/chris-olson.html doesn't exist** — Only PBS, John Kew, The Kitchen, Pickleball Effect have reviewer pages.
7. **Homepage uses JS to render paddles** — The `products-grid` div is empty in static HTML. JS loads `data/paddles.json` and maps paddles. Sorting the JSON changes homepage order.
8. **AggregateRating schema** — Google deprecated `Review` schema for products. `AggregateRating` is still valid but requires numeric star ratings from sources (we don't have them). Don't fabricate ratings.
9. **SEO meta description** — Use `seo_meta_description` field in paddle JSON for SEO; the UI shows correct name, no confusion.
10. **Build all output files** — Always run `python3 build.py` after modifying data or scripts, then commit ALL output files.

---

## Useful Commands

```bash
# Check live site
curl -sL -o /dev/null -w "%{http_code}" https://pickleballreviewer.com/
curl -sL -o /dev/null -w "%{http_code}" https://www.pickleballreviewer.com/

# Check paddle page
curl -sL -o /dev/null -w "%{http_code}" https://pickleballreviewer.com/pages/paddles/{paddle-id}.html

# Check JSON data
curl -sL https://pickleballreviewer.com/data/paddles.json | python3 -c "import sys,json; d=json.load(sys.stdin); print(len(d['paddles']), 'paddles')"

# Check sitemap
curl -sL https://pickleballreviewer.com/sitemap.xml | grep -c "<loc>"

# Build site
cd /Users/7p/myFiles/brainstormer/pickleball-review-hub && python3 build.py

# Git commit & push (triggers Vercel deploy)
git add -A && git commit -m "message" && git push

# List paddle IDs
grep '"id":' data/paddles.json

# Count reviews
grep -c '"author":' data/paddles.json

# Find paddles with 1 review
python3 -c "import json; d=json.load(open('data/paddles.json')); print([p['name'] for p in d['paddles'] if len(p.get('written_reviews',[])) == 1])"
```

---

## Adding a New Paddle (Quick Reference)

1. Research paddle from verified sources (Pickleball Studio, JohnKew, The Kitchen)
2. Add entry to `data/paddles.json` (use existing paddle as template)
3. Run `python3 build.py`
4. Verify output: `curl -sL https://pickleballreviewer.com/pages/paddles/{id}.html | grep -c {name}`
5. Commit & push: `git add -A && git commit -m "add: {paddle name}" && git push`
6. Wait 60s for Vercel deploy

---

## Adding a Review to an Existing Paddle

1. Find review URL from verified source (Pickleball Studio, JohnKew, or The Kitchen)
2. Open `data/paddles.json`, find paddle by `id`
3. Append review to `written_reviews` array (use existing review as template)
4. Run `python3 build.py`
5. Verify: `curl -sL https://pickleballreviewer.com/pages/paddles/{id}.html | grep -c "{reviewer name}"`
6. Commit & push

---

## What to Do Next (Recommended)

1. **Submit to Google Search Console** — Need GA4 property setup (G-6EL1LX9CG6 is already on site)
2. **Submit to Bing Webmaster Tools** — 5-minute setup
3. **Add authority paddles** — 29/31 are power; add 3-4 control/all-court paddles (Spartus P1 Control, Vatic Pro Saga, Honolulu J2FC+)
4. **Add John Kew/PBS reviews** to single-review paddles (Ripple V2, Coral Pro, CRBN 3X, etc.)
5. **Write follow-up guide** — "Paddle Weight Guide" or "Fiberglass vs Graphite Face"
6. **Share in communities** — Reddit, FB groups, Discord

---

*Document last updated: 2026-12-13*
*Project: Pickleball Reviewer — pickleballreviewer.com*
