---
name: frescopa-rebrand
description: "Use when rebranding a site built on the Frescopa demo base (scdemos, Document Authoring) into another brand using CONTENT ONLY, from a public source website: e.g. 'rebrand this Frescopa site to <brand> using <url>', 'turn the Frescopa base into a <brand> site', 'make this a <brand> site, no code changes'. Runs end to end: decisions up front, source crawl, mapping to the existing Frescopa blocks, import of every source page, header/footer/homepage/A-B variant/search rewrite, removal of all base-brand content (local, Document Authoring, preview), data-sheet and block-library rebrand, verification and publish. Not for code or design changes (brand-setup, building-blocks) and not for the scdemos/demo customer-demo flow (customer-demo)."
metadata:
  version: "1.2.0"
---

# Rebrand the Frescopa base to a new brand (content only)

The Frescopa base is a finished demo site: blocks, styles, templates and integrations stay as
they are. A rebrand replaces **content only** — pages, fragments, sheets, library samples —
with the new brand's real content from its public site, then removes every trace of Frescopa
that content can reach, and publishes. Everything here was learned on the WKND rebrand
(`wknd.site` → `scdemos/mywknd`); follow it in order and most of the usual back-and-forth
disappears.

Paths below are relative to the workspace root. `content/` is a symlink (use `find -L`).
`{org}/{site}` come from `.migration/project.json` (`previewOrg`/`previewSite`).

## Hard rules (read first)

1. **No code changes.** Never edit `blocks/`, `scripts/`, `styles/`, `templates/`, `head.html`,
   `404.html`, `icons/` or other served files. Import tooling under `tools/importer/` and files
   under `migration-work/` are allowed (the site never loads them). Things only code can fix go
   in the final report (step 12), not in the site.
2. **Only real source content.** Never invent claims, prices, dates, testimonials, statistics,
   people or places. Rewording/shortening source text for layout is fine when the user asked
   for it (step 7); the facts must stay the source's.
3. **Remote writes need explicit approval in the current user message** (Document Authoring
   upload/delete, preview, publish, un-preview). If the message doesn't say it, ask with
   AskUserQuestion and put the exact action in the option description ("Upload these 8 pages
   and 2 sheets to Document Authoring, then preview and publish exactly those 10 items"). The
   approval covers only what the option says — a later "republish everything" needs a new
   question. If a write is blocked by the safety guard, don't retry or work around it; give the
   user the guard's wording to send.
4. **Local first.** Every page, fragment and sheet you upload must first exist with the same
   content under `content/` (sheets as `content/<path>.json`).
5. **Deleting local files:** say which files and why in 1–2 sentences, then run one plain
   `rm -r content/a content/b …` with full paths — nothing chained, no variables, wildcards,
   `find -delete`, or `cd`. Never delete the whole `content/` folder.
6. **Shell quirks of this sandbox:** never `cd` inside a compound command (use absolute paths);
   Python's `urllib` fails TLS here — fetch with `curl`, process with `python3 -I`; `rm -rf
   "$VAR"` is blocked — write a fresh output folder instead of clearing one.
7. **Browser memory is shared:** one page at a time, close the browser when done; prefer
   `browser_evaluate` checks over screenshots.
8. **Pictures in local files are `<picture><img src="…" alt="…"></picture>` only.** Never add
   `<source srcset>` entries with local `/media-da/…` paths: the workspace's sync to Document
   Authoring stores the `<img>` as a hosted image but leaves `<source>` paths untouched, so DA
   Layout mode (and DA previews) show broken images. Imported pages (plain `<img>`) are fine.

## Step 0 — Write the rebrand kit (first action, every session)

This skill is a single file. Before anything else, write each file in **Appendix A** verbatim
with the Write tool (create folders as needed), then `chmod +x migration-work/rebrand-kit/*.sh`:

| File | Purpose |
|---|---|
| `migration-work/rebrand-kit/da-list.py` | recursive Document Authoring inventory |
| `migration-work/rebrand-kit/bulk-job.sh` | bulk preview / publish / un-preview with polling |
| `migration-work/rebrand-kit/brand-scan.sh` | leftover base-brand scan of local content |
| `migration-work/rebrand-kit/compare-text.py` | text compare of a local page vs a DA/upload file |
| `migration-work/rebrand-kit/da-audit.py` | DA reference audit: picture sources, stored images, `-json` links, link targets, sheet publish state; writes fixed copies |
| `tools/importer/utils/brand-utils.js` | importer helpers (link/image/alt rules, block builders) |
| `tools/importer/transformers/brand-cleanup.js` | keeps only parser output, drops source chrome |

`migration-work/` is git-excluded and `tools/importer/` is tooling the site never loads, so this
is not a code change.

## Step 1 — Ask every decision up front (one AskUserQuestion, ≤4 questions)

Before any work, look at the source homepage and the base content (step 2), then ask:

| Question | Recommended default |
|---|---|
| Base content with no source equivalent (Frescopa products, membership, stats, events, quotes, banners) | **Remove it** (local, Document Authoring and preview) |
| Where links point | **Internal pages** of the rebranded site (import every source page) |
| Homepage A/B test (`experiments/home-hero/challenger-1`) | **Rebuild the challenger** with a different real source hero |
| Author block library (`content/docs/library/**`) | **Rebrand where possible**, neutral brand wording where no source fits |
| Other markets (e.g. `de`) | **Mirror what the source has** for that language; else remove the market |

Also tell the user, without asking: pages go under this site's market root (`/en/…`, see
step 3), the logo "F" mark / 404 page / structured-data publisher are code and will stay.

## Step 2 — Inventory (read-only)

```bash
K=migration-work/rebrand-kit
python3 -I $K/da-list.py {org} {site} /tmp/rebrand/da-all.json        # everything in DA
find -L content -name '*.plain.html' | sort                            # local pages
curl -s https://admin.da.live/source/{org}/{site}/metadata.json        # site settings sheet
curl -s https://admin.da.live/source/{org}/{site}/redirects.json
curl -s https://admin.da.live/list/{org}/{site}/en/data                # data sheets
```

Note: local content and DA usually match; DA stores images under hidden per-page folders
(`content.da.live/{org}/{site}/<dir>/.<page>/<file>-<hash>.jpg`) while local imported pages keep
source image URLs.

## Step 3 — Crawl and classify the source

- Try `sitemap.xml`; if missing, BFS-crawl links under the source language root with `curl`
  (cap ~150 pages) and save raw HTML to `/tmp/rebrand/crawl/`.
- Open one page per type in the browser and dump headings/paragraphs/images/component classes
  (`main` subtree, skip header/footer) to learn the DOM. AEM Core Components sites expose
  `.cmp-teaser`, `.cmp-image-list__item`, `.cmp-tabs__tab/__tabpanel`, `.cmp-accordion__item`,
  `.cmp-contentfragment` (`dl` details), `.cmp-byline`, `.cmp-list__item`.
- **Paths:** this site's code treats the first two-letter path segment as the language
  (`scripts/shared.js` `getMarket`). Source paths like `/us/en/x.html` must become `/en/x`.
  Set `SOURCE_ROOT`/`TARGET_ROOT` in the importer utils (step 5).

## Step 4 — Map page types to existing blocks (no new blocks)

Use these proven mappings (block → authoring format already supported by the base):

| Source content | Frescopa block / style |
|---|---|
| Homepage hero / carousel slide | `hero home`: image row, content row (eyebrow p ≤80 chars, h1, lede p, `<strong>` primary + `<em>` secondary button), optional `<ul>` of links = floating cards. Omit the proof-chip list if no stats |
| Quick links | `cards tiles` (keep every tile the same shape: title only, or title + one short line each) |
| Article lists | `cards stories` (image, h3 link, ~100-char description) |
| Product/trip grids | `cards` (image, h3 link, ~100-char description) |
| Featured teaser | `columns media` + section style `ink` |
| Closing CTA | default content + section style `flame, center` |
| Article page | `template: article` metadata (author, date, description, image) + `hero` (h1 only — the template adds "By … · date") + first image in a **`prose`** section (NOT `cover, tight`: cover expects a caption and leaves the image looking left-aligned) + body in `prose` + "up next" as `cards tiles` (h3 link + date) in a `sunken` section. **No author/byline section.** |
| Detail page with tabs (trip/product) | `hero` (image, eyebrow, h1) + `table (no-header, striped)` for facts + `tabs` block in its own section + one section per tab with Section Metadata `Tab Id` / `Tab Title`. Only ONE tab group per page |
| Listing with category tabs | hero + `h2` + `tabs` + one section per category with `cards` |
| FAQ | `hero` + `faq` (question / answer rows) in a `sunken` section |
| People (team, contributors) | `cards` (portrait alt = name, h3 name, p role). **One page per group** — the header can't deep-link to anchors (DA strips `#hash`) |
| Search | keep `en/search` (`search tabs`); rebrand title, placeholder, disclaimer; set `content-source` to the brand's Content AI index name (ask; AI answers fail until that index exists) |

Avoid: `related-articles` (reads the published query index — old brand until republished),
placeholder social links (`#facebook`), and empty sections (DA may drop them).

## Step 5 — Build the importer (tooling only)

The kit (step 0) already wrote `tools/importer/utils/brand-utils.js` and
`tools/importer/transformers/brand-cleanup.js`. Then write, per source page type, one parser
`tools/importer/parsers/<brand>-<type>-page.js` (see the parser pattern below).

- In `brand-utils.js` set `ORIGIN`, `SOURCE_ROOT`, `TARGET_ROOT`; adapt the content-fragment DAM
  mapping (`/content/dam/<site>-shared/...`) and `DAM_SLUGS` to the source.
- One parser per page type, instance selector `main`; each parser replaces `main` with the
  blocks of step 4 and writes its own `Metadata` block (the import script does not run the
  generic head-meta rule). Use `params.fragments.push({ element, path })` to write extra
  documents from one source page (used to split About Us into one page per group).
- `tools/importer/page-templates.json`: one template per type, `blocks: [{ name: '<parser>',
  instances: ['main'] }]`, `urls: [...]`. For each template write
  `tools/importer/import-<template>.js` with the standard shape from the `excat-import-script`
  skill (one parser, transformers `[cleanup, ...late, ...corrections]`), with three changes:
  pass `url: params.originalURL || url` to the parser; **do not** call
  `WebImporter.rules.createMetadata` (parsers write their own Metadata block); map the output
  path with `.replace(/^\/us\/en(?=\/|$)/, '/en')` (your SOURCE_ROOT → TARGET_ROOT) and
  `/en` → `/en/index`.
- **Parser pattern** (`export default function parse(element, { document, url, params })`):
  read the source DOM inside `element` (= `main`), build an array of nodes with the helpers
  (`block(document, 'Cards (tiles)', rows)`, `sectionMeta`, `hr`, `tag`, `link`, `picture`,
  `richContent`, `cleanClone`), end with `hr` + `metadata(document, {...})`, then
  `replaceWith(element, nodes)`. A cell holding several elements is an array inside the cell:
  `[[[h1, p]]]` (one row, one cell) — `[[h1, p]]` makes two cells.
- Image rules (all in `brand-utils.js`): use the 1600px rendition only when the source's
  `data-cmp-widths` lists 1600, else the img's own `src` (otherwise 404s); trim paragraph-long
  alt text to its first sentence; content images without alt get their section heading.
- Links: map source pages to internal paths, keep DAM files (PDFs) absolute, unwrap `#`
  placeholder links.

Validate, bundle, **trial in a scratch folder first**, inspect, then import for real:

```bash
SCRIPTS=/home/node/.excat-marketplaces/excat-marketplace/excat/skills/excat-content-import/scripts
node $SCRIPTS/validate-bulk-import.js
$SCRIPTS/aem-import-bundle.sh --importjs tools/importer/import-<template>.js
node $SCRIPTS/run-bulk-import.js --import-script tools/importer/import-<template>.bundle.js \
  --urls /tmp/rebrand/one-url.txt --output-dir /tmp/rebrand/trial --force     # trial
node $SCRIPTS/run-bulk-import.js --import-script tools/importer/import-<template>.bundle.js \
  --urls tools/importer/urls-<template>.txt --force                            # real
node $SCRIPTS/add-urls-to-template.js --template <template> --urls tools/importer/urls-<template>.txt
```

After the real run: every internal `href` must resolve to a `content/<path>.plain.html`; HEAD-
check every image URL (`curl -I`, expect 200).

## Step 6 — Chrome, homepage, A/B variant, search (direct edits of existing files)

- **Header** `content/fragments/nav.plain.html`, sections in order: brand (`<p><a
  href="/en/">BRAND</a></p>`), nav (`<ul>` of `<li><p><a>Section</a> — intro</p><ul>` sub-links
  `— description`, optional `<strong>` promo`</ul>`), tools (market `<ul>`, Search link
  `/en/search`, Sign In link, `labels` block with `Home` = "BRAND home"). Drop the announcement
  section and the "Join"/cart links. Sub-links must be pages, not `#anchors`.
- **Footer** `content/fragments/footer.plain.html`, written for the compact layout:
  section 1 = `<p><a href="/en/">BRAND</a></p><ul>` section links `</ul>`; section 2 = one
  copyright paragraph (current/next year, use "©" — the font lacks "Ⓒ"). No market-links section
  (it renders as plain links because DA strips trailing slashes). Switch the layout on in
  `metadata.json` (step 9): `footer-layout: legal`.
- **Homepage** `content/en/index.plain.html`: keep the block structure, fill from the source
  homepage, remove sections with no source; normalize card descriptions (step 7). Images as
  `<picture><img></picture>` only (rule 8) — this applies to every hand-edited page, the A/B
  challenger, other market homepages, search and library samples.
- **A/B challenger** `content/experiments/home-hero/challenger-1.plain.html`: copy of the new
  homepage with a different real hero (e.g. another carousel slide); button labels as the user
  wants (e.g. "Explore Other Adventures"). Keep the homepage's `experiment*` metadata rows.
- **Other market homepage** (e.g. `content/de/index.plain.html`): mirror the source's page for
  that language. Remove the market's own nav/footer fragments so it falls back to `/fragments/*`.
- **Search** `content/en/search.plain.html`: rebrand visible text, add an `image` metadata row
  (otherwise the share image falls back to the Frescopa logo).

## Step 7 — Even out text so layouts look symmetrical

Cards render at the height of the tallest card. Rewrite card descriptions to **~95–105
characters each** (homepage stories/products, listing pages, all tab copies) from the source's
own facts; keep tile rows uniform (all one line or all two). Check in the preview:

```js
// browser_evaluate: per cards block, unique card heights must be a single value
() => [...document.querySelectorAll('main .cards')].map(c => [...new Set([...c.querySelectorAll(':scope > ul > li')].map(li => Math.round(li.getBoundingClientRect().height)))])
```

## Step 8 — Remove base-brand content everywhere

1. **Local:** delete every Frescopa page/fragment/experiment with no new-brand equivalent (rule
   5). Keep neutral fragments the code loads: `fragments/peek`, `fragments/feedback`,
   `fragments/got-feedback`, `fragments/newsletter`, `forms/*` thank-you pages.
2. **Document Authoring** (after approval): compare `da-all.json` with local; delete every DA
   document not kept locally — except site config (`metadata.json`, `redirects.json`,
   `placeholders.json`, `docs/library/*.json`, `forms/*.json`, `*/forms/*.json`) and the shared
   artwork in `/media/`. Delete Frescopa-only sheets (`en/data/offers.json`,
   `en/data/app.json`, `en/studio/capabilities.json`). Probe each deleted page's hidden image
   folder (`/list/{org}/{site}/<dir>/.<page>`) and delete those files too.
   `curl -X DELETE https://admin.da.live/source/{org}/{site}/<path>` → 204.
3. **Preview/live:** deleted pages stay on `.aem.page` — un-preview them with
   `bash migration-work/rebrand-kit/bulk-job.sh {org} {site} preview paths.json` where paths.json has `"delete": true`; check live returns
   404 too.

## Step 9 — Sheets and settings (Document Authoring JSON, local copy first)

Fetch each from DA, rewrite locally under `content/`, upload, verify `data` round-trips:

- `en/data/events.json` (dated rows only — use real dates such as article publish dates),
  `locations.json` (real destinations; map pins x/y are placement only), `contact-form.json`,
  `booking-form.json` + `booking-experiences.json`, `trial-form.json` + `trial-options.json`
  (consent wording, phone, topics, confirmation → `/forms/contact-us-thanks`).
- `en/placeholders.json`: cart/order labels (`order-next` mentions "concierge").
- `metadata.json` (row `**/**`): `footer-layout` = `legal`; new column `peek` = `off` (hides the
  "Demo Area" tab); per-market rows: `nav`/`footer` → `/fragments/nav`, `/fragments/footer`.
  Optionally `social-share` = `off` (the share dock overlaps footer links on wide screens).
- `redirects.json`: keep `/` → `/en/`; **add `/en` → `/en/` and `/de` → `/de/`** — DA stores
  `/en/` links as `/en`, which 404s (logo link).

Upload: `curl -X POST -F "data=@content/<path>.json;type=application/json"
https://admin.da.live/source/{org}/{site}/<path>.json`.

## Step 10 — Block library

Rebrand `content/docs/library/**` with 2–3 parallel general-purpose subagents (≈12 files each).
Give each the exact file list and these rules: keep block classes/variants/rows/config keys/
`library-container-*`/`library-metadata` exactly; replace all base-brand text with facts from
the new brand pages already imported (list them); links only to existing local pages; no
browser; finish with `brand-scan.sh` on their files. Spot-check 5–10 facts they used with
`grep` against the imported pages.

## Step 11 — Verify, then publish

1. `bash migration-work/rebrand-kit/brand-scan.sh content` → no hits (review false
   positives such as source text "arctic circle").
2. Rendered scan in the preview, one page at a time, every page: visible text, attributes
   (`alt`, `aria-label`, `href`), `document.title`, `og:image` not `default-meta-image.png`, no
   broken images (`img.complete && !naturalWidth`). Library/forms/experiments pages show the
   *published* header/footer locally — not a content problem.
3. **Upload pages to DA** (after approval):
   - Page already in DA (it has `content.da.live` images): download DA's version, apply the
     same text/structure edits, and compare text with the local file —
     `python3 -I migration-work/rebrand-kit/compare-text.py content/<p>.plain.html up.html`
     must print `SAME` — then upload that file.
   - New page: wrap the local file as `<body><header></header><main>…</main><footer></footer></body>`;
     replace source image URLs with DA-hosted copies when they exist (match by file stem).
   - `curl -X POST -F "data=@up.html;type=text/html" https://admin.da.live/source/{org}/{site}/<p>.html`,
     then re-download and compare again.
4. **DA reference audit — after every upload or workspace sync, and before publishing:**

   ```bash
   python3 -I migration-work/rebrand-kit/da-audit.py {org} {site} content /tmp/rebrand/audit
   ```

   It reads every DA page/fragment (read-only) and reports: picture sources that are not
   stored DA images (fixed copy: sources take the picture's stored `<img src>`), stored images
   that don't exist, sheet links DA stored as `…-json` (fixed copy: `….json`), internal links
   with no target, and every linked `.json` sheet's state in DA / preview / live. Then:
   - Compare each file in `audit/fixed/` with its local page (`compare-text.py` → `SAME`) and
     upload those copies — after approval.
   - Publish linked sheets that are live 404 but exist in DA (typically `forms/newsletter.json`,
     `forms/contact-us.json`, `<lang>/forms/newsletter.json`) — after approval.
   - Report sheets missing everywhere (e.g. `/en/data/products.json` for the library catalog
     sample) instead of inventing data.
   - Also fix the local file so the next sync doesn't re-break DA (rule 8).
   Notes: `content.da.live` answers 401 without credentials — check image existence through
   `admin.da.live/source/…` (the script does). DA Layout mode runs the site's A/B test, so a
   broken challenger can look like a broken homepage — audit `experiments/**` too. A workspace
   sync can rewrite DA documents at any time; re-run the audit right before publishing.
5. **Publish** (after approval): `bash migration-work/rebrand-kit/bulk-job.sh {org} {site} preview paths.json` then the same with `live`.
   Web paths: `/en/` for `en/index`, no `.html`; sheets keep `.json`.
   **After any `metadata.json` change, republish every page** — published pages keep their old
   metadata until republished (ask first if not already approved).
6. Live check: `/`, `/en`, `/de` redirect; logo click lands on `/en/`; footer is the compact
   layout; no `.peek`; card heights equal; article first image aligned with body images
   (same `left`/`width`); new pages have breadcrumbs "Home / Parent / Page".

## Step 12 — Persist and report

- Direct edits of imported pages: offer to persist them (`excat:excat-persist-content-edit`).
  Correction keys are the report `url` **including `.html`**. Prefer changing the parser when
  the change applies to every page of a type (e.g. drop the author section).
- Final report: pages added/changed/removed per surface (local, Document Authoring, preview,
  live), and the code-only leftovers the user must fix in the base. Known list for the Frescopa
  base (report these; never change code):
  - "F" logo mark (`blocks/header/header.js` `LOGO_MARK`, `icons/logo.svg`)
  - structured-data publisher "Frescopa" (`scripts/schema.js`)
  - `404.html` title/link text
  - default share image `default-meta-image.png`
  - cookie banner text (`scripts/consent/*.json`)
  - footer copyright alignment, social icons limited to Instagram/LinkedIn/YouTube
  - published files `llms-demo.txt`, `calendar/open-house.ics`, `tools/frescopa-studio/`
  - demo-platform endpoints (`demo.bbird.live`) and martech IDs in `metadata.json`

## Appendix A — Kit files (write verbatim in step 0)

### `migration-work/rebrand-kit/da-list.py`

```python
"""List every document and file in a Document Authoring site (recursive).

Usage: python3 -I da-list.py <org> <site> <out.json>
Uses curl (Python's own TLS has no CA bundle in this sandbox); credentials are injected
automatically when the user's Adobe opt-in is on. Hidden image folders ("/.page/") are not
listed by DA; probe them per page (see SKILL.md, step 8).
"""
import json
import subprocess
import sys

org, site, out_file = sys.argv[1], sys.argv[2], sys.argv[3]
out = []


def ls(path):
    r = subprocess.run(['curl', '-s', f'https://admin.da.live/list{path}'], capture_output=True, text=True, check=False)
    try:
        items = json.loads(r.stdout)
    except ValueError:
        print('ERR', path, r.stdout[:120], file=sys.stderr)
        return
    for i in items:
        if i.get('ext'):
            out.append(i['path'])
        else:
            ls(i['path'])


ls(f'/{org}/{site}')
json.dump(sorted(out), open(out_file, 'w'), indent=0)
print(len(out), 'items ->', out_file)
```

### `migration-work/rebrand-kit/bulk-job.sh`

```bash
#!/bin/bash
# Run an Edge Delivery bulk job and wait for it.
# Usage: bulk-job.sh <org> <site> <preview|live> <paths.json> [<workspace-root>]
#   paths.json: {"paths":["/en/","/fragments/nav","/metadata.json"],"forceUpdate":true}
#   add "delete": true to un-preview / un-publish the listed paths.
# Only run after the user explicitly approved this exact remote action.
# Writes the job details to <workspace-root>/migration-work/preview-publish/last-job.json.
ORG="$1"; SITE="$2"; TOPIC="$3"; PATHS="$4"; ROOT="${5:-.}"
OUT=$(mktemp -d)
curl -s -X POST -H "Content-Type: application/json" --data-binary @"$PATHS" \
  "https://admin.hlx.page/$TOPIC/$ORG/$SITE/main/*" -o "$OUT/job.json"
SELF=$(python3 -I -c "import json,sys; print(json.load(open(sys.argv[1]))['links']['self'])" "$OUT/job.json") || { cat "$OUT/job.json"; exit 1; }
for i in $(seq 1 60); do
  curl -s "$SELF" -o "$OUT/state.json"
  STATE=$(python3 -I -c "import json,sys; j=json.load(open(sys.argv[1])); print(j.get('state'), j.get('progress'))" "$OUT/state.json")
  case "$STATE" in stopped*) break;; esac
  sleep 5
done
echo "$TOPIC: $STATE"
curl -s "$SELF/details" -o "$OUT/details.json"
python3 -I -c "
import json,sys; j=json.load(open(sys.argv[1]))
bad=[r for r in j.get('data',{}).get('resources',[]) if r.get('status') not in (200,204)]
print('  failures:', bad if bad else 'none')" "$OUT/details.json"
mkdir -p "$ROOT/migration-work/preview-publish" && cp "$OUT/details.json" "$ROOT/migration-work/preview-publish/last-job.json"
```

### `migration-work/rebrand-kit/brand-scan.sh`

```bash
#!/bin/bash
# Scan local content for leftover base-brand wording. Usage: brand-scan.sh [content-dir]
# Exit 0 = clean. Review hits by hand: some words are legitimate in the new brand's own text
# (e.g. "the arctic circle" in a WKND article).
DIR="${1:-content}"
TERMS='frescopa|velo points?|member week|care\+|concierge|circle (plus|signature|insider|member)|frescopa house|morning roast|business desk'
echo "== files naming the old brand"
find -L "$DIR" -iname '*fresc*'
echo "== text/attribute hits"
grep -rIniE "$TERMS" --include='*.html' --include='*.json' "$DIR" | cut -c1-200
echo "== links to commonly removed base pages/fragments"
grep -rhoE '(href|src)="[^"]*"' --include='*.html' "$DIR" | grep -iE '/(stories|products|membership|support|offers|booking|locations|experiences|events|explore|collections|whats-new|press|services|guides|studio|cart)(/|"|#)|/fragments/(campaigns|offers|audiences|announcements|booking|start-trial|trial-confirmed|login-teaser)' | sort | uniq -c
```

### `migration-work/rebrand-kit/compare-text.py`

```python
import sys,re,html
def norm(s):
    m=re.search(r'<main>(.*)</main>',s,re.S); s=m.group(1) if m else s
    s=re.sub(r'<img[^>]*alt="([^"]*)"[^>]*>',r' [img \1] ',s)
    s=re.sub(r'<[^>]+>',' ',s); s=html.unescape(s)
    return ' '.join(s.split())
a=norm(open(sys.argv[1]).read()); b=norm(open(sys.argv[2]).read())
if a==b: print('SAME')
else:
    i=next((k for k in range(min(len(a),len(b))) if a[k]!=b[k]),min(len(a),len(b)))
    print('DIFF at',i,'| local:',a[max(0,i-30):i+60],'| DA:',b[max(0,i-30):i+60])
```

### `migration-work/rebrand-kit/da-audit.py`

```python
"""Audit every Document Authoring page/fragment for broken references and write fixed copies.

Usage: python3 -I da-audit.py <org> <site> <content-dir> <out-dir>
Checks (read-only; nothing is uploaded):
  1. <picture> sources: every <source srcset> and <img src> must be a stored DA image
     (https://content.da.live/...). Local workspace paths (/media-da/...) break in DA
     Layout mode. Fixed copy: sources take the picture's own stored <img src>.
  2. Stored images exist (checked through admin.da.live; content.da.live answers 401
     without credentials, which says nothing about existence).
  3. Sheet links: DA can store `/x/y.json` links as `/x/y-json`, which 404. Fixed copy:
     `-json` -> `.json`.
  4. Internal links resolve to a DA document; linked .json sheets exist on preview AND live.
Fixed copies land in <out-dir>/fixed/<doc path>; compare each with the local page
(compare-text.py) before uploading, and upload only with the user's explicit approval.
"""
import html
import json
import os
import re
import subprocess
import sys

org, site, content_dir, out_dir = sys.argv[1:5]
ROOT = f'/{org}/{site}'
PREVIEW = f'https://main--{site}--{org}.aem.page'
LIVE = f'https://main--{site}--{org}.aem.live'


def curl(url, *args):
    return subprocess.run(['curl', '-s', *args, url], capture_output=True, text=True, check=False).stdout


def status(url):
    return curl(url, '-o', '/dev/null', '-w', '%{http_code}')


items = []


def ls(path):
    try:
        listing = json.loads(curl(f'https://admin.da.live/list{path}'))
    except ValueError:
        return
    for i in listing:
        (items.append(i['path']) if i.get('ext') else ls(i['path']))


ls(ROOT)
docs = [p for p in items if p.endswith('.html')]
web = set()
for p in items:
    w = p[len(ROOT):]
    if w.endswith('.html'):
        w = w[:-5]
        if w.endswith('/index'):
            web.update({w[:-5], w[:-6] or '/'})
    web.add(w)

try:  # redirect sources (e.g. /, /en) are valid link targets
    web.update(r.get('source', '') for r in json.loads(curl(f'https://admin.da.live/source{ROOT}/redirects.json')).get('data', []))
except ValueError:
    pass

report = {'pictures_fixed': {}, 'pictures_unfixable': {}, 'json_links_fixed': {},
          'missing_images': [], 'missing_links': {}, 'sheets': {}}
stored, sheets = set(), set()
os.makedirs(os.path.join(out_dir, 'fixed'), exist_ok=True)

for p in docs:
    doc = p[len(ROOT) + 1:]
    src = curl(f'https://admin.da.live/source{p}')
    fixed = src

    def fix_picture(m):
        pic = m.group(0)
        img = re.search(r'<img[^>]*src="(https://content\.da\.live[^"]+)"', pic)
        if not img:
            if re.search(r'src="(?!https://)', pic):
                report['pictures_unfixable'].setdefault(doc, []).append(pic[:160])
            return pic
        new = re.sub(r'(<source[^>]*srcset=")(?!https://)[^"]+(")', lambda x: x.group(1) + img.group(1) + x.group(2), pic)
        if new != pic:
            report['pictures_fixed'][doc] = report['pictures_fixed'].get(doc, 0) + 1
        return new

    fixed = re.sub(r'<picture>.*?</picture>', fix_picture, fixed, flags=re.S)
    fixed, n = re.subn(r'(href="/[^"#?]+?)-json(")', r'\1.json\2', fixed)
    if n:
        report['json_links_fixed'][doc] = n
    stored.update(re.findall(r'(?:src|srcset)="(https://content\.da\.live[^"]+)"', fixed))
    for h in re.findall(r'href="(/[^"]*)"', fixed):
        path = html.unescape(h).split('#')[0].split('?')[0].rstrip('/') or '/'
        if path.endswith('.json'):
            sheets.add(path)
        elif path not in web and not path.startswith('/demo-docs'):
            report['missing_links'].setdefault(path, []).append(doc)
    if fixed != src:
        target = os.path.join(out_dir, 'fixed', doc)
        os.makedirs(os.path.dirname(target), exist_ok=True)
        open(target, 'w').write(fixed)

for u in sorted(stored):
    if status('https://admin.da.live/source' + u[len('https://content.da.live'):]) != '200':
        report['missing_images'].append(u)
for s in sorted(sheets):
    report['sheets'][s] = {'da': status(f'https://admin.da.live/source{ROOT}{s}'),
                           'preview': status(PREVIEW + s), 'live': status(LIVE + s)}

json.dump(report, open(os.path.join(out_dir, 'report.json'), 'w'), indent=1)
print(f"{len(docs)} docs | pictures fixed in {len(report['pictures_fixed'])} docs "
      f"({sum(report['pictures_fixed'].values())}) | unfixable pictures in {len(report['pictures_unfixable'])} docs | "
      f"-json links fixed in {len(report['json_links_fixed'])} docs | missing stored images {len(report['missing_images'])} | "
      f"missing link targets {len(report['missing_links'])}")
for s, st in report['sheets'].items():
    if st['live'] != '200':
        print(f"  sheet {s}: da {st['da']} preview {st['preview']} live {st['live']}")
for path, by in report['missing_links'].items():
    print(f'  missing link target {path} <- {sorted(set(by))[:3]}')
print(f'fixed copies: {out_dir}/fixed/   report: {out_dir}/report.json')
```

### `tools/importer/utils/brand-utils.js`

```js
/* eslint-disable */
/* global WebImporter */

// Shared helpers for importing a source brand site into the Frescopa base's existing blocks.
// CONFIGURE these three values per rebrand (see SKILL.md, step 5):
export const ORIGIN = 'https://wknd.site';      // source site origin
export const SOURCE_ROOT = '/us/en';            // source language root (no trailing slash)
export const TARGET_ROOT = '/en';               // this site's market root (must be /<2-letter>)

// Content-fragment slugs that differ from their page slugs.
const DAM_SLUGS = {
  'surf-camp-in-costa-rica': 'surf-camp-costa-rica',
};

/** Absolute source URL. */
export function abs(url) {
  try { return new URL(url, ORIGIN).href; } catch (e) { return url; }
}

/** Map a source link to this site's page path; external links stay absolute; placeholders return null. */
export function mapHref(href) {
  if (!href) return null;
  const raw = href.trim();
  if (!raw || raw.startsWith('#') || raw.startsWith('javascript:')) return null;
  if (/^(mailto|tel):/i.test(raw)) return raw;
  let u;
  try { u = new URL(raw, ORIGIN); } catch (e) { return null; }
  const host = u.hostname.replace(/^www\./, '');
  if (host !== new URL(ORIGIN).hostname.replace(/^www\./, '') && !/localhost/.test(host)) return u.href;
  // AEM sites may prefix pages with /content/<site>; DAM paths keep their prefix
  let p = u.pathname;
  if (!p.startsWith('/content/dam/')) p = p.replace(/^\/content\/[^/]+(?=\/)/, '');
  // DAM files (PDFs, images) stay on the source; content-fragment links map to their page
  if (p.startsWith('/content/dam/') && /\.[a-z0-9]{2,5}$/i.test(p)) return u.href;
  // ADAPT per source: content-fragment links (here WKND's /content/dam/wknd-shared/en/<section>/<slug>)
  const dam = p.match(/^\/content\/dam\/wknd-shared\/en\/(adventures|magazine)\/([^/]+)/);
  if (dam) return `${TARGET_ROOT}/${dam[1]}/${DAM_SLUGS[dam[2]] || dam[2]}`;
  if (p === SOURCE_ROOT || p === `${SOURCE_ROOT}.html` || p === `${SOURCE_ROOT}/`) return `${TARGET_ROOT}/`;
  if (p.startsWith(`${SOURCE_ROOT}/`)) return `${TARGET_ROOT}/${p.slice(SOURCE_ROOT.length + 1).replace(/\.html$/, '')}${u.hash || ''}`;
  return u.href;
}

/** Rewrite every link in root; unwrap placeholder links. */
export function fixLinks(root) {
  [...root.querySelectorAll('a')].forEach((a) => {
    const href = mapHref(a.getAttribute('href'));
    if (!href) { a.replaceWith(...a.childNodes); return; }
    [...a.attributes].forEach((at) => { if (at.name !== 'href') a.removeAttribute(at.name); });
    a.setAttribute('href', href);
  });
  return root;
}

/** Best image URL for an image element or its Core Components wrapper (1600px rendition). */
export function imgUrl(el) {
  if (!el) return '';
  const holder = el.closest?.('[data-cmp-src]') || el.querySelector?.('[data-cmp-src]');
  const tpl = holder?.getAttribute('data-cmp-src');
  const widths = (holder?.getAttribute('data-cmp-widths') || '').split(',').map((w) => w.trim());
  // only renditions the source lists are served: use 1600px when listed, else the image's own src
  if (tpl && tpl.includes('{.width}') && widths.includes('1600')) return abs(tpl.replace('{.width}', '.1600'));
  const img = el.tagName === 'IMG' ? el : (el.querySelector('img') || holder?.querySelector('img'));
  if (img?.getAttribute('src')) return abs(img.getAttribute('src'));
  return tpl ? abs(tpl.replace(/(\.\d+)?\{\.width\}/, '')) : '';
}

export function altOf(el) {
  const img = el?.tagName === 'IMG' ? el : el?.querySelector('img');
  const alt = (img?.getAttribute('alt') || '').replace(/\s+/g, ' ').trim();
  // some source alt texts are whole paragraphs: keep their first sentence
  if (alt.length > 160) {
    const m = alt.match(/^.{20,}?[.!?](?=\s|$)/);
    return m ? m[0] : alt.slice(0, 160);
  }
  return alt;
}

/** New <img> for the given source image element. */
export function picture(document, el, alt) {
  const src = imgUrl(el);
  if (!src) return null;
  const img = document.createElement('img');
  img.src = src;
  img.alt = alt !== undefined ? alt : altOf(el);
  return img;
}

export function text(el) {
  return (el?.textContent || '').replace(/\s+/g, ' ').trim();
}

export function tag(document, name, content, attrs = {}) {
  const e = document.createElement(name);
  Object.entries(attrs).forEach(([k, v]) => e.setAttribute(k, v));
  if (content === undefined || content === null) return e;
  (Array.isArray(content) ? content : [content]).forEach((c) => {
    if (c === null || c === undefined) return;
    e.append(typeof c === 'string' ? document.createTextNode(c) : c);
  });
  return e;
}

export function link(document, href, label) {
  return tag(document, 'a', label, { href });
}

export function block(document, name, cells) {
  return WebImporter.Blocks.createBlock(document, { name, cells });
}

export function sectionMeta(document, obj) {
  return block(document, 'Section Metadata', Object.entries(obj).map(([k, v]) => [k, v]));
}

export function metadata(document, obj) {
  const rows = Object.entries(obj).filter(([, v]) => v);
  return block(document, 'Metadata', rows);
}

export function hr(document) {
  return document.createElement('hr');
}

/** Copy of a rich-text element with classes, styles and data attributes removed and links mapped. */
export function cleanClone(el) {
  const c = el.cloneNode(true);
  [c, ...c.querySelectorAll('*')].forEach((n) => {
    [...n.attributes].forEach((at) => {
      if (!['href', 'src', 'alt', 'colspan', 'rowspan'].includes(at.name)) n.removeAttribute(at.name);
    });
  });
  c.querySelectorAll('b').forEach((b) => {
    const s = c.ownerDocument.createElement('strong');
    s.append(...b.childNodes); b.replaceWith(s);
  });
  c.querySelectorAll('i').forEach((i) => {
    const s = c.ownerDocument.createElement('em');
    s.append(...i.childNodes); i.replaceWith(s);
  });
  return fixLinks(c);
}

/** Content images without alt text get the heading of the section they sit in. */
export function altFromHeadings(nodes, fallback = '') {
  let heading = fallback;
  nodes.forEach((n) => {
    if (/^H[1-6]$/.test(n.tagName)) heading = (n.textContent || '').replace(/\s+/g, ' ').trim();
    else if (n.tagName === 'IMG' && !n.getAttribute('alt') && heading) n.setAttribute('alt', heading);
  });
  return nodes;
}

/** Rich-text children (p, headings, lists, blockquotes, images) of a container, in order. */
export function richContent(document, root, { skip = () => false } = {}) {
  const out = [];
  if (!root) return out;
  root.querySelectorAll('p, h2, h3, h4, h5, h6, ul, ol, blockquote, img, [data-cmp-src]').forEach((el) => {
    if (el.parentElement?.closest('p, ul, ol, blockquote, li, h2, h3, h4, h5, h6')) return;
    if (skip(el)) return;
    if (el.matches('img, [data-cmp-src]')) {
      if (el.tagName === 'IMG' && el.closest('[data-cmp-src]') && root.contains(el.closest('[data-cmp-src]'))) return;
      const img = picture(document, el);
      if (img && !out.some((o) => o.tagName === 'IMG' && o.src === img.src)) out.push(img);
      return;
    }
    if (!text(el)) return;
    out.push(cleanClone(el));
  });
  return out;
}

/** "Thursday, 9 Jul 2020" -> "2020-07-09" */
export function isoDate(str) {
  const m = String(str || '').match(/(\d{1,2})\s+([A-Za-z]{3})[a-z]*\s+(\d{4})/);
  if (!m) return '';
  const months = ['jan', 'feb', 'mar', 'apr', 'may', 'jun', 'jul', 'aug', 'sep', 'oct', 'nov', 'dec'];
  const mi = months.indexOf(m[2].toLowerCase());
  if (mi < 0) return '';
  return `${m[3]}-${String(mi + 1).padStart(2, '0')}-${m[1].padStart(2, '0')}`;
}

export function slug(s) {
  return String(s || '').toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
}

export function pageMeta(document) {
  const get = (sel) => document.querySelector(sel)?.getAttribute('content') || '';
  return {
    title: (document.querySelector('title')?.textContent || '').trim(),
    description: get('meta[name="description"]'),
    image: get('meta[property="og:image"]'),
  };
}

/** Replace the parsed element's content with the generated nodes. */
export function replaceWith(element, nodes) {
  element.replaceChildren(...nodes.filter(Boolean));
}
```

### `tools/importer/transformers/brand-cleanup.js`

```js
/* eslint-disable */
/* global WebImporter */

/**
 * Keep only the page content the page parsers generate inside <main>; drop the source
 * header, footer, cookie banners and scripts around it.
 */
export default function transform(hookName, element) {
  if (hookName !== 'afterTransform') return;
  const main = element.querySelector('main');
  if (main) element.replaceChildren(...main.childNodes);
  element.querySelectorAll('script, style, noscript, iframe, link, meta').forEach((n) => n.remove());
}
```
