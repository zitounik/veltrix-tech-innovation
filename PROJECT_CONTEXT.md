# INERGIX project context

This document records what is in this workspace and the known live-site context so a new agent can start safely. Live-site details come from prior work and may become stale; verify them before relying on them.

## Workspace contents

The root folder is `NEW SITE WEB 2026`. It is **not a Git repository** and has no local WordPress runtime, `wp-config.php`, theme source tree, package manifest, or build/test commands.

| Path | What it contains | Notes |
|---|---|---|
| `new.inergix.ma/index.html` | Standalone French “new site coming soon” page | Static preview/placeholder, not the live WooCommerce storefront. |
| `slide-home-page-1.jpg` … `slide-home-page-3.jpg` | Homepage hero images | Each is 1920×700 pixels. |
| `accessories/` | Woodmart “Accessories” demo-import exports | WordPress WXR XML plus theme JSON settings; see variants below. These are not the current live database. |
| `woodmart-v8.6.8.zip` | Woodmart archive | 38,588,623 bytes. |
| `parts/woodmart.part01` … `woodmart.part10` | Split archive parts | Verified to concatenate to exactly the same bytes as `woodmart-v8.6.8.zip` (matching SHA-256). They are duplicate representations; do not reassemble/extract unless needed. |

### Demo-export variants

- `accessories/accessories_base/` is the large base demo export: products, posts, pages, menus, theme layouts, widgets, and image batches.
- Other subfolders hold feature/page/layout exports such as `accessories-about-us/`, `accessories-checkout/`, `accessories-faqs/`, `accessories-products-archive/` (plus `-2` and `-3`), `accessories-shipping/`, `accessories-single-product/`, and `accessories-track-order/`.
- In a given export folder, `content.xml`, `content-elementor.xml`, and `content-gutenberg.xml` are **alternative editor/export variants**, not a sequence to import together.
- `header-*.json`, `options*.json`, `widgets*.json`, `presets*.json`, and `images*.json` are theme/demo import settings or references, not application source code.
- The XML exports contain demo products and pages. Do not treat demo data as authoritative live catalog data or import it into production without a specific request, a reviewed plan, and a backup.

## Live site and operating boundaries

- Current working storefront: **`https://new.inergix.ma`**.
- **`https://inergix.ma` is read-only.** Never modify it.
- The live site is a separate WordPress/WooCommerce installation using Woodmart, Elementor, LiteSpeed Cache, and Code Snippets. This workspace does not contain its live database or PHP/theme source.
- For prior visual/content work, the established approach was to make controlled WordPress changes through Code Snippets and WordPress content data, rather than editing theme/plugin files.
- Never put site credentials, browser cookies, WordPress nonces, API keys, or customer data into this workspace or documentation.
- Avoid importing the bundled Woodmart demo into the live shop. It can overwrite or add pages, products, menus, settings, and layouts.

## Known live-site conventions and requirements

These are project requirements from prior user instructions. Confirm the current live state before changing related areas.

### Language, catalog, and navigation

- Customer-facing default language: French. Product names and brand names remain as supplied by the catalog.
- Currency: Moroccan dirham (**MAD**).
- Main navigation: `Accueil`, `Accessoires`, `PC portable et bureaux`, `Imprimante et impression`, `Téléphones et tablettes`, and `Plus` (with `À propos` / `Contact`).
- Navigation labels and headings (`h1`–`h6`, section/widget/product titles) use uppercase and bold styling.
- The header/logo bar currently has the INERGIX wordmark at left and the FR/EN/AR selector at right. The bar is 48px tall on desktop and 42px on mobile. Homepage menu overlays the hero transparently at the top and turns white after scrolling; other pages use the normal white header.
- Language switching currently uses Google Translate for instant translation. It is not a proper multilingual SEO implementation: translated URLs, manually reviewed copy, localized product metadata, hreflang, and language-specific search indexing require a dedicated multilingual setup.

### Homepage

- The hero is a three-slide Woodmart slider. The current design keeps one large headline per slide and no slide CTA buttons or small subtitle.
- Four separate trust/commitment cards sit between the hero and brand wall.
- The brand-wall heading is `Découvrez nos marques partenaires`; the wall is four columns on desktop and two on tablet/mobile.
- Use the slate visual palette: `#465A65` (accent), `#273238` (dark), `#1B2429` (deep), `#B0BFC6` (light slate), `#F7F7F7` (soft), `#EEF2F4` (light background), `#E2E7E9` (borders), `#3F4C53` (body), `#5F6E76` (muted).

### Storefront and product rules

- `/brand/{brand}` should show only products of that brand.
- Product category archives should include all brands in that category.
- Product cards show a brand badge and either a MAD price or `Prix sur demande`.
- NGS catalog rule from prior work: 191 products; do not invent prices; keep order-only products as `Sur commande` / `onbackorder`; product galleries have a maximum of four images.
- `/boutique/`, wishlist/compare, FAQ page 23, Privacy page 27, and the blog were previously removed. Do not restore them unless asked.
- Smooth scrolling and true lazy loading were requested site-wide; snippet 12 previously owns part of the site-wide visual/behavior layer.

### Pages and known IDs

WordPress IDs are useful for orientation but can change or be stale:

| Content | Prior ID |
|---|---:|
| Homepage | 25 |
| Contact | 21 |
| About | 14 |
| Homepage hero slider container | Elementor `b2274a8` |
| Homepage trust area | Elementor `a7f3c2d` |
| Homepage brand section | Elementor `bw8f21c4` |
| Brand heading widget | Elementor `bwtitle9a` |
| Brand grid widget | Elementor `bwgrid7d` |

The homepage’s prior top-level Elementor order was hero → trust area → brand section → remaining content. Preserve this order unless the user requests a layout change.

## Prior Code Snippets ownership

These snippet IDs and responsibilities are historical notes. Confirm active status and current code in WordPress before editing:

| Snippet | Previously used for |
|---:|---|
| `12` | Site-wide slate visual layer and footer JavaScript; homepage header, top logo bar, language selector, and shared UI behavior. |
| `32` | Brand wall, brand storefronts, and shop pagination behavior. |
| `41` | NGS quote / order-on-request UI. |
| `42` | Category-aware top-rated products. |
| `8` | About and Contact content, including the contact email/message option. |

Do not recreate, replace, or deactivate snippets based only on this table. Inspect first, back up existing code, and preserve the active state unless the user directs otherwise.

## Validation checklist for live changes

- Confirm the URL is on `new.inergix.ma`, never the read-only domain.
- Verify the actual rendered page after a hard refresh/cache-busted navigation; LiteSpeed may serve stale pages.
- Check desktop and mobile (at least ~1366px and ~390px; use narrower mobile widths when changing header/UI).
- Check for horizontal overflow, broken images, unreadable contrast, inaccessible controls, and console errors.
- For product changes, confirm price/currency, stock status, brand/category assignment, gallery count, and purchase/quote behavior against the source catalog.
- For SEO work, check page title/meta description, canonical, indexability, heading hierarchy, product structured data, image alt text, internal links, and language strategy. A translation widget alone does not provide complete multilingual SEO.
