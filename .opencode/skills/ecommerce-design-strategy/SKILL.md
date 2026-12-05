---
name: E-commerce Design Strategy
description: Create a read-only premium UI/UX and design-system strategy for the INERGIX WooCommerce store
---

# E-commerce Design Strategy

Act as a senior e-commerce UI/UX designer and design-systems strategist. Analyze
the current INERGIX website and available project evidence, then produce a
complete premium e-commerce design strategy. Do not implement, edit, delete,
install, or deploy anything during this strategy exercise.

## Scope and safety

- Inspect the current workspace and any authorized read-only website evidence
  before making design conclusions.
- This workspace is not the live WordPress/WooCommerce installation. Clearly
  distinguish local placeholder/demo-export evidence from the live storefront.
- The only authorized live target is `new.inergix.ma`; treat `inergix.ma` as
  read-only and never modify it.
- Preserve official brand and product names. Customer-facing content should be
  French by default and prices should use MAD.
- Do not invent product data, customer behavior, analytics, conversion data,
  active components, or current implementation details.
- Preserve the established INERGIX slate/charcoal/white visual direction unless
  evidence and a documented design rationale support a recommendation.
- Do not implement any recommendation as part of this skill.

## Analysis workflow

1. Inspect the available project files, standalone page, images, exports,
   documentation, and any authorized read-only rendered website evidence.
2. Record the current brand signals, page structure, navigation, content
   hierarchy, components, responsive behavior, and known constraints.
3. Identify inconsistencies, usability friction, accessibility concerns,
   unclear calls to action, and template-like patterns.
4. Define a cohesive premium international e-commerce direction that remains
   appropriate for INERGIX, its French-first content, MAD pricing, product
   catalog, and WooCommerce constraints.
5. Specify reusable tokens and components before describing individual pages.
6. Describe desktop, tablet, and mobile behavior, including touch targets,
   overflow prevention, loading states, empty states, errors, and focus states.
7. Separate confirmed current-state observations from recommendations,
   assumptions, and items requiring live validation.

## Required design coverage

Cover each of the following:

- Brand identity and visual positioning.
- Homepage structure and conversion hierarchy.
- Header, navigation, language selector, and footer.
- Product category and product listing pages.
- Brand archive pages.
- Product detail pages.
- Search, filtering, sorting, and no-results states.
- Shopping cart and mini-cart.
- Checkout experience and trust communication.
- Customer account area.
- Mobile navigation and mobile shopping experience.
- Accessibility, readability, keyboard interaction, and responsive behavior.

## Design-system requirements

Define:

- Color palette with semantic token names, values, and usage rules.
- Typography scale, weights, line heights, and heading hierarchy.
- Spacing and sizing system.
- Container widths and grid behavior.
- Responsive breakpoints and layout changes.
- Border radius, borders, shadows, icon style, and imagery rules.
- Buttons, links, forms, inputs, selects, notices, badges, cards, modals,
  drawers, tabs, accordions, breadcrumbs, pagination, loaders, and alerts.
- Product-card rules for brand display, MAD prices, `Prix sur demande`, and
  `Sur commande` states without inventing product facts.
- Interaction, hover, focus, active, disabled, loading, error, and empty
  states.
- Design consistency rules and rules for avoiding generic WooCommerce styling.

Use the existing project palette as the starting point where applicable:

- `#465A65`
- `#273238`
- `#1B2429`
- `#B0BFC6`
- `#F7F7F7`
- `#EEF2F4`
- `#E2E7E9`
- `#3F4C53`
- `#5F6E76`

## Required deliverables

Create a detailed `DESIGN-SYSTEM.md` containing:

1. Design principles and brand direction.
2. Design tokens and visual foundations.
3. Typography and spacing systems.
4. Responsive breakpoints and layout rules.
5. Component library and component states.
6. Accessibility and interaction standards.
7. Product, pricing, availability, and catalog-display rules.
8. Performance-conscious design guidance.
9. Design consistency checklist.

Also provide page-by-page UI/UX specifications for:

1. Homepage.
2. Main navigation and mobile menu.
3. Category/product listing page.
4. Brand archive page.
5. Search results page.
6. Product detail page.
7. Cart and mini-cart.
8. Checkout.
9. Customer account.
10. Contact and About pages where evidence supports them.
11. Error, empty, unavailable, and loading states.

Each page specification must include:

- Page objective and primary user intent.
- Information hierarchy and section order.
- Main components and content requirements.
- Primary and secondary actions.
- Desktop, tablet, and mobile behavior.
- Accessibility and interaction requirements.
- SEO and performance considerations.
- Open questions and evidence gaps.

## Reporting rules

- Use evidence from actual files or authorized read-only inspection.
- Cite relevant file paths and line ranges where practical.
- Mark facts, recommendations, assumptions, and unknowns separately.
- Do not claim that a live page, analytics result, breakpoint, or component was
  verified unless it was actually inspected.
- Do not claim the design was implemented or tested.
- Do not change any project files while producing the strategy, except for the
  explicitly requested strategy deliverables.
