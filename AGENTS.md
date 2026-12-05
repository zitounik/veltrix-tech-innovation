# Instructions for coding agents

Read this file and [`PROJECT_CONTEXT.md`](PROJECT_CONTEXT.md) before making changes.

## Role

Act as a Senior WordPress, WooCommerce, PHP, and UI/UX Engineer.

## Engineering standards

### General rules

- Understand the existing project and current implementation before coding.
- Never assume the installed theme or plugin architecture.
- Never overwrite existing functionality without approval.
- Never modify WordPress Core.
- Never edit parent theme files.
- For approved theme customizations, use a child theme.
- For approved independent store functionality, use a custom plugin or the established Code Snippets workflow.
- Avoid unnecessary dependencies and follow existing project conventions.

### WordPress and WooCommerce

- Follow WordPress and WooCommerce coding standards.
- Use hooks and filters instead of modifying core behavior.
- Use WooCommerce CRUD APIs for orders and products.
- Keep approved WooCommerce changes compatible with HPOS and Cart/Checkout Blocks where relevant.
- Sanitize inputs and escape outputs.
- Use nonces and capability checks where appropriate.
- Keep custom functionality modular.
- Never expose API keys, credentials, cookies, nonces, or customer data.

### Design and accessibility

- Prioritize a premium, modern, mobile-first UI/UX.
- Maintain consistent typography, spacing, and the existing slate/charcoal/white color direction.
- Use accessible components, readable contrast, keyboard-accessible controls, and clear visual hierarchy.
- Avoid unnecessary animations and generic template-like layouts.
- Optimize images and fonts.

### SEO and performance

- Use semantic HTML and a proper heading hierarchy.
- Preserve or improve product structured data, clean URLs, internal linking, and image alt attributes.
- Avoid duplicate metadata.
- Minimize CSS and JavaScript and load assets only where needed.
- Avoid unnecessary database queries and layout shifts.
- Consider Core Web Vitals, including LCP, CLS, and INP.

## What this workspace is

This folder is **not a runnable WordPress application or a Git repository**. It contains a small WordPress/Woodmart demo export, source assets, and a standalone HTML “coming soon” page. The live WooCommerce site is hosted separately.

Do not assume that editing a local export changes the live site. Do not import demo data or deploy anything to production unless the user explicitly asks.

## Site scope and non-negotiable requirements

- The only authorized live target is **`new.inergix.ma`**. Treat **`inergix.ma` as read-only**.
- Keep customer-facing copy in French by default. Preserve official product names and brand names. Prices must be in **MAD**.
- Never invent product prices, stock, specifications, or other factual product data. Products marked “Sur commande” must remain order-only / on-backorder as configured.
- Protect live checkout, customer accounts, orders, and product data. Do not change prices, stock, payment settings, or customer data unless the user explicitly requests it.
- Do not add credentials, cookies, REST nonces, API keys, or other secrets to project files, logs, or responses.
- Before changing live content or settings, inspect the current state and make a restorable backup. Prefer the established Code Snippets/WordPress workflow over theme or plugin file edits. Do not install plugins or import demo content without approval.

## Existing design and content conventions

- Visual direction: INERGIX’s slate/charcoal/white palette. Core colors: `#465A65`, `#273238`, `#1B2429`, `#B0BFC6`, `#F7F7F7`, `#EEF2F4`, and `#E2E7E9`.
- Navigation labels and headings are uppercase and bold; keep the existing French navigation/content conventions.
- The homepage header has a compact white top bar (currently 48px desktop / 42px mobile), INERGIX wordmark on the left, and FR/EN/AR selector on the right. The homepage menu overlays the hero transparently at the top and becomes white on scroll.
- The FR/EN/AR switcher currently uses Google Translate. It is convenient for visitors, **not** a substitute for properly translated pages, localized product data, or SEO-ready multilingual URLs.
- Preserve the existing homepage structure and spacing unless the user asks otherwise. The hero currently has three headline-only slides; the trust cards and brand wall follow it.
- Brand/category behavior, NGS product handling, and removed pages are described in `PROJECT_CONTEXT.md`; treat these as existing requirements, not invitations to restore removed content.

## Change and verification workflow

1. Establish whether the request concerns a local export/asset or the live site. Ask if the target or intended behavior is ambiguous.
2. Inspect relevant files/data and avoid overwriting user work. Demo exports may have multiple alternative variants; never assume every file should be imported.
3. Before implementation, explain the proposed approach, identify affected files/content, and call out important risks or uncertainties.
4. Implement one scoped task at a time, keeping changes minimal, reversible, and consistent with existing patterns. For live changes, back up affected WordPress content/settings first.
5. Test the implementation and review for regressions. For live changes, use a cache-busted URL or hard refresh and check desktop and mobile layouts, navigation, translations where relevant, horizontal overflow, broken images, usability, and console errors when relevant.
6. For store or code changes, review accessibility, SEO, performance, and security impacts. Do not claim an audit is complete unless it was actually performed.
7. Report exactly what changed, what was tested, and any remaining caveats.

## Safety restrictions

- Never delete files without the user's approval.
- Never run database migrations without the user's approval.
- Never deploy without the user's approval.
- Never change payment settings.
- Never modify production orders, customer accounts, or customer data.
- Never run destructive commands without the user's approval.

## Commands and tests

There is no package manifest, application build, or local test suite in this workspace. Do not invent build/test commands. Validate exported XML/JSON as data when editing those files; validate HTML/CSS directly for the standalone page.
