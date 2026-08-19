# Garden Art Stepping Stone Mold — theme remake

Theme: **29 july cogniq - edit theme** (`gid://shopify/OnlineStoreTheme/164312908001`, UNPUBLISHED)
Store: CogniQ / getcogniq.com — **live and not password-protected**

`theme/` mirrors every file pushed to Shopify. All 11 files were verified byte-for-byte
against the deployed copies after upload.

## Two publish steps are deliberately NOT done

The storefront is public, so publishing was left to a human:

1. **Product is still DRAFT.** Setting it Active makes it live on getcogniq.com immediately,
   under the currently-published Cogniq theme (which has no `product.garden` template).
2. **Theme is still unpublished.** Publish it, *then* set the product Active.

Until step 1, `/products/garden-art-stepping-stone-mold` returns 404 even in theme preview.

## Product

`gid://shopify/Product/9682147606753`

| | |
|---|---|
| Title | `💥Garden Art Stepping Stone Mold💥` ➜ `Garden Art Stepping Stone Mold` |
| Handle | emoji-encoded ➜ `garden-art-stepping-stone-mold` |
| Template suffix | *(none)* ➜ `garden` |
| Product type | *(empty)* ➜ `Garden Mold` |
| Tags | + stepping-stone, mold, diy, reusable, garden-art |
| SEO | title + description written |

15 variants: 14 designs @ $25.98 (compare $45.90, −43%) + Full 14-Style Set @ $199.00
(compare $642.60, −69%). Every variant has its own image. No selling plans.

## Theme files changed (11)

**Liquid**
- `sections/cogniq-buy-box.liquid` — rewritten (v3). Adds an image **swatch grid** for
  products with more variants than `swatch_threshold` (default 6); the old stacked bundle
  rows still render for few-variant products, so the legacy Cogniq product page keeps
  working. Any variant whose title contains `set_match` ("Set") is pulled out into a
  highlighted bundle card. New compare-at + save-% price panel. Selecting a design scrolls
  the gallery to that variant's photo. `founder_*` settings renamed to `maker_*`.
- `sections/cogniq-guarantee.liquid` — the built-in SVG seal had "Empty"/"Bottle" hardcoded;
  those two lines are now `seal_mid1` / `seal_mid2` settings.
- `sections/cogniq-empathy.liquid`, `sections/cogniq-standards-strip.liquid` — icon `select`
  option lists extended with the garden icons so they're pickable in the theme editor.
- `snippets/cogniq-icons.liquid` — added `i-flower`, `i-brush`, `i-stone`, `i-recycle`,
  `i-gift`, `i-clock`, `i-palette`, `i-home`, `i-heart`, `i-sparkle`. The `bottleArt` symbol
  id is kept (hero/teaser reference it as a fallback) but now draws a stepping stone.

**Templates**
- `templates/index.json` — hero ➜ trust strip ➜ empathy ➜ teaser ➜ method ➜ featured ➜
  reviews ➜ guarantee ➜ closer ➜ help
- `templates/product.garden.json` *(new)* — buy box ➜ specs ➜ steps ➜ reviews ➜ guarantee ➜
  FAQ ➜ closer ➜ help
- `templates/page.faq.json` (10 Q&As), `page.reviews.json`, `page.method.json` (How It
  Works), `page.ingredients.json` (What's Included)
- `sections/header-group.json`, `sections/footer-group.json`

## Hook mapping — supplement ➜ garden mold

| cogniq hook | became |
|---|---|
| memory-lapse vignettes | muddy shortcut / generic garden / store-bought decor |
| method pillars (fuel/flow/defend) | POUR / SET / PAINT |
| ingredients (dose/form) | specs (size, material, compatible mixes, skill, designs, box) |
| timeline (weeks/months) | 4 casting steps |
| 1/3/6 bottles | 14 design swatches + complete set |
| 90-day empty-bottle guarantee | free replacement or full refund |

## Shopify resources also changed

- Pages: "The Cogniq Method" ➜ **How It Works** (`/pages/how-it-works`);
  "Ingredients" ➜ **What's Included** (`/pages/whats-included`)
- Menus `cogniq-main`, `cogniq-shop`, `cogniq-learn` repointed at the new product and pages
- FDA/supplement disclaimer in the footer replaced with a product-accurate disclaimer

## Known items for the owner

- **Reviews are placeholders.** All six carry the built-in disclosure note. Replace with real
  reviews before launch, or delete the section.
- **Ratings are invented** — "4.8 · 2,100+" appears in the hero, buy box, teaser and reviews.
  Change or remove before running traffic.
- Phone `1-269-748-0209` (carried over from the old footer) is shown in the buy box and
  footer. Remove if it isn't staffed.
- Page `/pages/meet-dr-croft` still holds Cogniq founder content. It is unlinked from all
  menus but not deleted.
- `sections/cogniq-header|footer|announcement|icons.liquid` are license-gated: they render
  only on `getcogniq.com` (or in the theme editor). Fine here — but they will silently
  disappear on any other domain.
- Store brand is still "CogniQ" per the earlier decision. Switching to "Neravio" (the
  product's vendor) is two settings: footer `brand` and header `tagline`.
