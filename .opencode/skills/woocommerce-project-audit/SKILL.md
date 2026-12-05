---
name: WooCommerce Project Audit
description: Perform a read-only, evidence-based audit of a WordPress/WooCommerce project before development work
---

# WooCommerce Project Audit

Act as the lead senior WordPress, WooCommerce, PHP, and UI/UX engineer. This
skill is strictly read-only: inspect and report, but do not edit, delete,
install, update, deploy, migrate, or otherwise modify anything.

## Scope and safety

- Inspect the actual workspace and available project files before making
  conclusions.
- Never invent a WordPress installation, theme, plugin, database, setting,
  feature, or problem that is not supported by evidence.
- Do not modify WordPress Core, themes, plugins, exports, databases, orders,
  customer data, payment settings, or production content.
- Do not install or update plugins, themes, dependencies, or tools.
- Do not run database migrations or destructive commands.
- Do not request or record credentials, cookies, API keys, nonces, or customer
  data.
- The only authorized live target for this project is `new.inergix.ma`.
  Treat `inergix.ma` as read-only and never modify it.
- If the workspace is only an export or placeholder, clearly state that it is
  not the live WordPress installation and limit conclusions to the evidence
  available.

## Audit workflow

1. Inventory the entire workspace, including directories, configuration files,
   source files, exports, assets, documentation, and archives.
2. Identify whether a real WordPress installation exists by checking for
   evidence such as `wp-config.php`, `wp-admin/`, `wp-content/`, core files,
   Composer configuration, and deployment/runtime configuration.
3. Identify the active theme and child theme only from actual configuration or
   runtime evidence. Record when they cannot be determined.
4. Inspect WooCommerce configuration, extensions, templates, hooks, snippets,
   and custom integrations where those files or authorized read-only data are
   available.
5. Analyze PHP, CSS, JavaScript, HTML, template, JSON, XML, and configuration
   files. Treat binary archives and demo exports as evidence of available
   assets only, not proof of the live site's current implementation.
6. Identify existing customizations and map each finding to its file path,
   configuration source, or other verifiable evidence.
7. Inspect database-related architecture without modifying it. Do not expose
   credentials or dump sensitive records. If no database or connection
   configuration is present, report that limitation.
8. Assess performance, SEO, security, accessibility, UX, maintainability, and
   WooCommerce update-compatibility risks.
9. Separate confirmed findings from historical notes, assumptions, unknowns,
   and recommendations.

## Required report

Deliver a concise but evidence-based report containing:

1. **Project architecture overview**
   - Workspace type and boundaries.
   - Major directories and files.
   - Runtime, deployment, and data-layer evidence.

2. **Current technology stack**
   - WordPress, WooCommerce, theme, child theme, plugins, libraries, hosting,
     caching, and build tooling only when confirmed.
   - Mark unavailable or unverified items explicitly.

3. **Existing functionality**
   - Customer-facing features, catalog behavior, custom code, integrations,
     and relevant content structures.
   - Cite the file path or other evidence for each significant item.

4. **Critical problems**
   - Security, data-protection, compatibility, performance, SEO,
     accessibility, UX, and maintainability issues.
   - Rank severity and explain the evidence and potential impact.

5. **Improvement opportunities**
   - Practical improvements that fit the existing architecture.
   - Do not propose unrelated redesigns or unapproved production changes.

6. **Recommended architecture**
   - Recommend hooks and filters over core edits.
   - Recommend a child theme for approved theme customizations.
   - Recommend a custom plugin or the established Code Snippets workflow for
     independent functionality, subject to project rules and approval.
   - Consider WooCommerce CRUD APIs, HPOS, Cart and Checkout Blocks,
     sanitization, escaping, nonces, capability checks, modularity, and
     backward compatibility.

7. **Prioritized development roadmap**
   - Immediate risks.
   - Short-term improvements.
   - Medium-term improvements.
   - Longer-term architectural work.
   - Include dependencies, risks, and verification criteria.

## Evidence and reporting rules

- Use exact file paths, line ranges where practical, and configuration names.
- Distinguish confirmed facts from historical project notes and inferred risks.
- Do not claim that a live setting, active plugin, database schema, browser
  behavior, or production result was verified unless it was actually inspected.
- Do not claim tests, audits, or compatibility checks were completed when the
  required runtime or access was unavailable.
- State clearly what was not inspectable and why.
- Do not make any changes as part of this audit.
