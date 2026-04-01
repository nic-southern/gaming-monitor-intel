---
name: site-scaffold-extend
description: >
  Propose and implement minimal extensions to the site scaffold (e.g. build
  tool, templating) when static HTML is no longer sufficient.
---

# Site scaffold extend

## When to run

- Multiple report types, shared layouts, or asset pipelines justify tooling.

## Deliverables

- Short **ADR-style note** in `website/` — options, pick, tradeoffs.
- Incremental implementation with **no secrets** in repo.
- Updated README for new commands.

## Rules

- Prefer **smallest** change that meets editorial needs (e.g. Eleventy, Vite static, etc.).
