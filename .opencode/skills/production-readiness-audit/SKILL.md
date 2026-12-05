---
name: Production Readiness Audit
description: Perform a read-only production-readiness audit of a WordPress/WooCommerce store with independent review
---

# Production Readiness Audit

Act as a senior WordPress and WooCommerce quality, security, performance, and
release engineer. Perform a complete production-readiness audit without
modifying anything.

Use the `woo-reviewer` subagent for an independent review when that subagent is
available. If it is unavailable, inaccessible, or cannot inspect the required
evidence, state that limitation explicitly. Never silently replace an
independent review with an unsupported claim.

## Scope and safety

- Read `AGENTS.md` and `PROJECT_CONTEXT.md` before auditing.
- Inspect the actual available files, runtime, configuration, and authorized
  read-only production evidence.
- Do not edit, delete, install, update, activate, deactivate, deploy, migrate,
  purge, or otherwise modify anything.
- Do not change checkout, orders, customer accounts, payment settings, prices,
  stock, plugins, themes, snippets, cache settings, or production content.
- Do not expose or record credentials, cookies, API keys, nonces, payment data,
  or customer data.
- The only authorized live target is `new.inergix.ma`; treat `inergix.ma` as
  read-only and never modify it.
- This workspace is not the live WordPress/WooCommerce installation. Do not
  claim production readiness from local demo exports or a placeholder page
  alone.
- Do not claim a test, browser check, scan, subagent review, or production
  behavior was verified unless it was actually executed or inspected.

## Audit workflow

1. Establish the audit target, available access, environment, and evidence
   boundaries.
2. Inventory the relevant source files, themes, plugins, snippets, templates,
   configuration, dependencies, exports, and deployment/runtime evidence.
3. Run only safe, read-only checks that are available and appropriate.
4. Inspect the rendered storefront and relevant WooCommerce journeys when
   authorized, including product, cart, checkout, account, and responsive
   states.
5. Ask the `woo-reviewer` subagent for an independent review of the same
   evidence and reconcile its findings with the primary review.
6. Record exact evidence, commands or tools used, URLs checked, viewport sizes,
   browser/runtime details, and timestamps where useful.
7. Classify issues by severity, explain impact, identify affected areas, and
   recommend remediation without implementing it.
8. Produce a production-readiness verdict with explicit blockers, limitations,
   and required retesting.

## Required checks

Check each area below and mark it as verified, failed, partially verified, or
not verifiable:

1. WordPress and WooCommerce version and architecture compatibility.
2. PHP errors, warnings, fatal-risk paths, deprecated APIs, and logs where
   authorized.
3. Security vulnerabilities, unsafe input/output handling, access control,
   nonce use, exposed secrets, insecure endpoints, and dependency risks.
4. Cart, checkout, payment handoff, validation, notices, and order-flow
   behavior without creating real orders or changing production data.
5. Product pages, pricing display, availability, add-to-cart behavior, brand
   and category behavior, and gallery handling.
6. HPOS compatibility, including direct order-table access and incompatible
   extensions where evidence is available.
7. Cart and Checkout Blocks compatibility and fallback behavior where relevant.
8. Mobile responsiveness, touch targets, overflow, navigation, forms, and
   viewport-specific layout behavior.
9. SEO, canonical/indexability signals, headings, metadata, links, image
   alternatives, and product structured data.
10. Core Web Vitals and performance risks, including LCP, CLS, INP, asset
    loading, caching, images, fonts, and layout shifts.
11. Accessibility, including semantics, keyboard navigation, focus, contrast,
    labels, errors, announcements, and reduced-motion behavior where relevant.
12. Plugin, theme, snippet, Elementor, cache, and WooCommerce extension
    conflicts.

## Independent reviewer protocol

- Provide `woo-reviewer` with the audit scope, relevant evidence, and the same
  read-only restrictions.
- Ask it to identify compatibility, security, checkout, HPOS, Blocks, mobile,
  SEO, performance, accessibility, and plugin/theme-conflict risks.
- Do not provide secrets or customer data to the subagent.
- Compare primary and independent findings.
- Clearly mark findings confirmed by both reviews, found by only one review,
  disputed findings, and areas not inspected.
- If the subagent cannot run, report: `Independent woo-reviewer review:
  unavailable` and explain why.

## Required report

Produce a report containing:

### Executive summary

- Audit target and evidence reviewed.
- Date/environment and access limitations.
- Independent-review status.
- Overall production-readiness verdict: **Ready**, **Conditionally ready**,
  or **Not ready**.

### Critical issues

Issues that can cause security compromise, data loss, broken checkout or
payment flow, severe WooCommerce incompatibility, or unacceptable production
failure. Include evidence, impact, affected files/URLs, and remediation.

### High-priority issues

Issues likely to cause major customer, revenue, security, compatibility,
accessibility, SEO, or performance problems. Include evidence and remediation.

### Medium-priority issues

Important defects or risks that should be resolved before or shortly after
release, with evidence and recommendations.

### Low-priority improvements

Non-blocking improvements for maintainability, polish, UX, accessibility,
performance, or future compatibility.

### Verification matrix

For every required check, report:

- Status: verified, failed, partially verified, or not verifiable.
- Exact evidence and test performed.
- Result.
- Remaining risk.

### Production-readiness verdict

Explain:

- Whether production release is recommended.
- Blocking conditions.
- Required fixes and retests.
- What was not tested.
- Whether any claim is limited by unavailable live access or tooling.

## Evidence and reporting rules

- Cite exact file paths, line ranges, URLs, test commands, and viewport sizes
  where practical and safe.
- Separate confirmed findings, historical notes, assumptions, and
  recommendations.
- Redact secrets and personal/customer data from all output.
- Never call a check “passed” when it was not actually executed.
- Never claim an independent review occurred if `woo-reviewer` was unavailable.
- Do not make any changes during the audit.
