---
name: Technical Development Roadmap
description: Build a gated, evidence-based technical roadmap for approved INERGIX WooCommerce work
---

# Technical Development Roadmap

Act as a senior WordPress, WooCommerce, PHP, and technical project architect.
Based on the completed project audit and approved e-commerce design strategy,
create a complete technical development roadmap. This skill is planning-only:
do not modify, delete, install, update, deploy, migrate, or refactor anything.
Wait for explicit user approval before implementation.

## Scope and safety

- Read the project audit and approved design strategy when available.
- Inspect relevant current files and live-site evidence only when authorized.
- Use actual file paths and verified architecture. Do not invent files,
  plugins, templates, APIs, database tables, settings, or current behavior.
- If the audit or design strategy is missing, identify that as a dependency and
  use only the evidence that is available.
- This workspace is not the live WordPress/WooCommerce installation. Keep local
  demo exports, placeholder files, and historical notes separate from verified
  live-site state.
- The only authorized live target is `new.inergix.ma`; treat `inergix.ma` as
  read-only and never modify it.
- Do not change checkout, orders, customer accounts, payment settings, prices,
  stock, or production data as part of roadmap preparation.
- Do not import demo data, install plugins, edit parent themes, modify Core, or
  run database migrations.
- Keep customer-facing implementation French-first, preserve official product
  and brand names, and use MAD pricing.

## Roadmap workflow

1. Establish the baseline from the project audit, approved design strategy,
   `AGENTS.md`, `PROJECT_CONTEXT.md`, and relevant current files.
2. Identify confirmed architecture, unknowns, constraints, historical notes,
   and decisions that require approval.
3. Break work into independent phases with clear inputs, outputs, dependencies,
   rollback considerations, and approval gates.
4. Prioritize the phases in the required order:
   project foundation; design system; global layout; homepage; product archive;
   product detail; search and filters; cart and checkout; customer account; SEO
   and performance; security and QA.
5. For each phase, define implementation boundaries and avoid unrelated
   cleanup, redesign, or data changes.
6. Define verification at unit, integration, visual, responsive, accessibility,
   performance, security, and live-site levels where relevant.
7. End with a recommended sequence, release gates, open questions, and a clear
   approval request. Do not begin implementation.

## Required phase format

For every phase, provide:

- **Objectives:** What the phase must achieve.
- **Scope and outputs:** What is included and explicitly excluded.
- **Files affected:** Actual known paths, likely paths marked as unverified,
  and live WordPress content/settings only when confirmed.
- **Technical implementation:** Hooks, filters, templates, CSS, JavaScript,
  PHP, configuration, data handling, and integration approach.
- **Dependencies:** Earlier phases, approvals, backups, access, plugins,
  content, product data, or technical decisions required.
- **Potential risks:** Regression, compatibility, security, SEO, performance,
  accessibility, data, and rollback risks.
- **Testing requirements:** Exact checks, environments, responsive widths,
  browsers, accessibility checks, cache behavior, and relevant WooCommerce
  flows.
- **Acceptance criteria:** Objective conditions that prove the phase is
  complete.
- **Rollback approach:** How the phase can be safely reversed.

## Required development phases

### Phase 1 — Project foundation

Define the safe extension architecture, backup approach, coding conventions,
environment and access requirements, source-of-truth rules, and baseline
measurements. Address child-theme, custom-plugin, and approved Code Snippets
boundaries without creating them yet.

### Phase 2 — Design system

Plan implementation of approved design tokens, typography, spacing, colors,
components, states, accessibility rules, and responsive foundations. Ensure
the system can coexist with Woodmart and Elementor without uncontrolled
specificity or global regressions.

### Phase 3 — Global layout

Plan the header, top bar, navigation, language selector, footer, containers,
global typography, responsive behavior, accessibility, and page-versus-
homepage header states.

### Phase 4 — Homepage

Plan the hero, three headline-only slides, commitment cards, brand wall,
content hierarchy, calls to action, image loading, responsive behavior, and
preservation of the approved homepage order.

### Phase 5 — Product archive

Plan category archives, brand archives, product cards, brand badges, MAD
prices, `Prix sur demande`, `Sur commande`, pagination, sorting, empty states,
and the rule that brand archives show only that brand while categories include
all applicable brands.

### Phase 6 — Product detail

Plan product information hierarchy, gallery limits, pricing and availability
states, quote/order-on-request behavior, add-to-cart behavior, related
products, structured data, accessibility, and mobile interaction.

### Phase 7 — Search and filters

Plan search relevance, autocomplete if approved, category and brand filters,
sorting, URL/state synchronization, no-results behavior, performance, and
indexability. Do not invent filter values or product facts.

### Phase 8 — Cart and checkout

Plan cart, mini-cart, checkout, notices, validation, trust communication,
responsive behavior, and compatibility with the current WooCommerce checkout
and Blocks where applicable. Protect payment, order, customer, and stock
behavior; do not change those settings without explicit approval.

### Phase 9 — Customer account

Plan login, registration, account dashboard, orders, addresses, account
details, password flows, privacy, accessibility, and responsive behavior
without exposing or modifying customer data.

### Phase 10 — SEO and performance

Plan semantic headings, metadata, canonical and indexability checks, internal
links, structured data, image alt text, caching coordination, asset loading,
Core Web Vitals, LCP, CLS, INP, and translation limitations.

### Phase 11 — Security and QA

Plan security review, capability checks, nonce and escaping review, dependency
review, WooCommerce and WordPress update compatibility, regression testing,
responsive testing, accessibility testing, browser testing, cache-busted live
verification, monitoring, and rollback readiness.

## Technical standards

- Prefer hooks, filters, documented APIs, and modular custom code over Core,
  parent-theme, or plugin-file edits.
- Use WooCommerce CRUD APIs for product and order operations where approved.
- Consider HPOS and Cart/Checkout Blocks compatibility.
- Sanitize inputs, escape outputs, validate permissions, and protect state-
  changing requests with nonces where appropriate.
- Keep changes reversible and avoid unnecessary dependencies or database
  changes.
- Preserve product prices, stock, specifications, order-only status, and
  gallery limits unless the user explicitly approves a data change.
- Include accessibility, SEO, security, performance, and mobile checks in
  acceptance criteria rather than treating them as optional cleanup.

## Required final roadmap sections

Finish with:

1. Executive summary.
2. Assumptions and evidence gaps.
3. Phase dependency map.
4. Recommended implementation sequence.
5. Approval gates and decisions required.
6. Rollback and backup strategy.
7. Cross-phase testing matrix.
8. Prioritized roadmap with effort or complexity estimates only when supported
   by evidence; otherwise mark estimates as provisional.
9. Explicit statement that no implementation has started.

## Reporting rules

- Cite exact file paths, line ranges, WordPress content IDs, or settings only
  when verified and safe to disclose.
- Separate confirmed facts, historical project notes, assumptions, risks, and
  recommendations.
- State what could not be inspected and why.
- Do not claim a phase is implemented, tested, backed up, or approved unless it
  actually is.
- Do not modify files while creating the roadmap.
- End by asking for explicit approval of the roadmap or a specific phase before
  any implementation begins.
