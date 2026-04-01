---
name: website-update
description: >
  Implement approved content on the static site: new pages, index updates,
  metadata, and accessibility basics in website/.
---

# Website update

## Steps

1. Take Content Editor handoff (slug, title, body path, disclaimer flags).
2. Add or update HTML (or markdown if pipeline exists) under `website/`.
3. Update `website/index.html` listing and navigation.
4. Run local preview per `website/README.md`.
5. Document deploy steps if CI/CD exists.

## Rules

- Escape/sanitize any untrusted HTML; prefer markdown→HTML pipeline if introduced later.
- Keep **SEO** basics: `<title>`, meta description, canonical if applicable.
