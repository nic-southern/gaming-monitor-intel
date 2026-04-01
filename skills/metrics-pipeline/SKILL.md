---
name: metrics-pipeline
description: >
  Implement or run a reproducible metrics pipeline with documented inputs,
  outputs, schedule, and compliance notes (ToS, rate limits).
---

# Metrics pipeline

## Deliverables

- `README` section: prerequisites, env vars, run command.
- Output artifacts under `data/` or agreed path with **manifest.json** (run id, timestamp, sources).
- Error handling notes and idempotency expectations.

## Rules

- No bypassing paywalls or authentication without explicit approval.
- Log **source URLs** in the manifest for traceability.
