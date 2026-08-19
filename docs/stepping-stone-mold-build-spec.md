# Stepping Stone Mold — theme remake build spec

Target theme: **29 july cogniq - edit theme** (`gid://shopify/OnlineStoreTheme/164312908001`, UNPUBLISHED)
Store: CogniQ / getcogniq.com · Branding: **kept as-is** (per decision) · Edit **in place**

New product: Garden Art Stepping Stone Mold
Source page: `https://pisania.com/products/💥garden-art-stepping-stone-mold💥`

## Status: BLOCKED on source content

`pisania.com` is denied by this environment's egress policy — the gateway returns
`403` to `CONNECT pisania.com:443` (proxy log: `kind: connect_rejected`). Both WebFetch
and curl fail identically. Per proxy policy this must not be routed around; the domain
needs allowlisting for the environment. Nothing was fetched from it.

Also missing: no garden/stone/mold images exist in Shopify Files yet (`files` query returns
0 matches), so product imagery has to come from the source page too.

## Existing architecture (mapped — reusable as-is)

Custom sections are all `cogniq-*` and are **settings-driven**: essentially all copy lives in
the template JSON, not the Liquid. This is why the remake is mostly a content swap.

### Home — `templates/index.json`
| order | section | role in the funnel |
|---|---|---|
| 1 | `cogniq-hero` | eyebrow, `<em>`-accented heading, subheading, product image, award badge, founder chip, 2 CTAs, sticky bar; `chip` + `float` blocks |
| 2 | `cogniq-standards-strip` | 5 icon/title/subtitle trust items *(currently disabled)* |
| 3 | `cogniq-empathy` | "Sound familiar?" — 3 pain vignettes + pivot paragraph |
| 4 | `cogniq-founder` | founder story, image, pull-quote, `cred` blocks |
| 5 | `cogniq-teaser` | product card: image, heading, description, price text, CTA |
| 6 | `cogniq-method` | 3 numbered pillars *(currently disabled)* |
| 7 | `cogniq-featured` | "As seen on TV" press feature |
| 8 | `cogniq-reviews` | score + count + 6 `review` blocks (source: shopify/trustpilot/inperson) |
| 9 | `cogniq-guarantee` | seal + `point` blocks *(currently disabled)* |
| 10 | `cogniq-closer` | final dual CTA + reassurance line |
| 11 | `cogniq-help` | floating help widget, `link` blocks |

### Product — `templates/product.cogniq.json`
`cogniq-buy-box` → `cogniq-ingredients` → `cogniq-timeline` → `cogniq-reviews` →
`cogniq-guarantee` → `cogniq-faq` → `cogniq-closer` → `cogniq-help`

### Chrome
- `sections/header-group.json`: `cogniq-icons` (SVG sprite) + `cogniq-announcement` (3 rotating items) + `cogniq-header`
- `sections/footer-group.json`: `cogniq-footer`
- Content pages: `page.faq.json`, `page.founder.json`, `page.ingredients.json`, `page.method.json`, `page.reviews.json`

## Hook mapping — supplement ➜ garden mold

| cogniq hook | stepping stone equivalent |
|---|---|
| empathy vignettes (memory lapses) | bare/muddy garden paths, boring patio, cost of paving |
| method pillars (fuel/flow/defend) | pour ➜ set ➜ reveal |
| `cogniq-ingredients` (dose/form/text) | kit contents & mold specs — size, pattern, material, reusability |
| `cogniq-timeline` (weeks 1–2 / month 1 / month 3) | cure timeline: mix ➜ 24h set ➜ finished path |
| buy-box bundles (1/3/6 bottles) | 1 / 2 / 4-pack mold bundles |
| "90-day empty bottle guarantee" | returns/guarantee terms from source page |

## Buy box mechanics (`sections/cogniq-buy-box.liquid`)

Reads directly from the Shopify product — no per-product Liquid changes needed:
- Gallery from `product.images`; falls back to `section.settings.image`, then to a `#bottleArt` SVG
- One `.cq-bundle` radio per `product.variants`, default = variant #2 (or #1 if <3 variants)
- Badge from `variant.metafields.custom.badge`, else auto `Save N%` from `compare_at_price`
- `variant.metafields.custom.supply_note` (under name) and `custom.per_note` (under price)
- Subscribe & Save toggle appears only if `product.selling_plan_groups` exist
- AJAX `/cart/add.js` + sticky add-to-cart bar

### Liquid edits still required (small, supplement-specific)
1. `cogniq-buy-box.liquid` — hardcoded `Formulated by` before the founder name
2. `cogniq-buy-box.liquid` — `Choose your supply` label
3. `cogniq-buy-box.liquid` — `#bottleArt` SVG fallback (also defined in `snippets/cogniq-icons.liquid`)
4. Schema `default:` strings across `cogniq-*` sections (cosmetic; affects newly added sections only)

## Execution order once unblocked
1. Upload product images to Shopify Files
2. Create the product (title, description, variants/bundles, compare-at prices, `custom.badge` / `custom.supply_note` / `custom.per_note` metafields)
3. Rewrite `templates/index.json` with the new funnel copy
4. Rewrite the product template against the new product handle
5. Rewrite `page.faq/founder/ingredients/method/reviews` templates
6. Apply the 4 Liquid edits above
7. Push via `themeFilesUpsert` (allowed — theme is unpublished)
