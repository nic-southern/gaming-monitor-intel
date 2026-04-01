# Workflows, reporting & heartbeats

## Reporting lines

All specialist agents report to **`project-manager`** (CEO & orchestrator). There is no matrix management in v1: escalations go **up** to the CEO, who re-delegates.

```mermaid
flowchart LR
  pm[project_manager]
  gm[gray_market_specialist]
  reg[regulated_igaming_analyst]
  leg[legal_compliance_analyst]
  de[data_engineer]
  osint[osint_research_analyst]
  ce[content_editor]
  web[fullstack_web_developer]
  pm --> gm
  pm --> reg
  pm --> leg
  pm --> de
  pm --> osint
  pm --> ce
  pm --> web
```

## Publishing pipeline

1. **Collect** — `osint-research-analyst` (and `data-engineer` for structured feeds) produces sourced raw material.
2. **Analyze** — `gray-market-specialist`, `regulated-igaming-analyst`, `legal-compliance-analyst` add domain interpretation; Legal output remains **non-advice**.
3. **Edit** — `content-editor` produces `intel/published/` artifacts and a publish checklist.
4. **Ship web** — `fullstack-web-developer` surfaces approved content under `website/`.
5. **Brief** — `project-manager` runs **executive-brief** for stakeholders.

## Suggested heartbeats

Configure these in Paperclip (or your scheduler) as appropriate for your cadence:

| Skill / cadence | Agent | Notes |
|-----------------|-------|--------|
| `org-heartbeat` | Daily | `project-manager` |
| `executive-brief` | Weekly | `project-manager` |
| `internet-intel-sweep` | Daily or 3×/week | `osint-research-analyst` |
| `regulated-market-radar` | Weekly | `regulated-igaming-analyst` |
| `gray-sweepstakes-scan` | Weekly | `gray-market-specialist` |
| `metrics-pipeline` | Per pipeline docs | `data-engineer` |
| `newsletter-compile` | Weekly | `content-editor` |

Adjust frequency based on cost and signal; the CEO should **delegate-intel** when priorities shift.

## Ticket / task conventions

- Use stable ids in handoffs: `GM-`, `REG-`, `LEG-`, `DATA-`, `OSINT-`, `ED-`, `WEB-`.
- Every outward-facing claim should have a **source URL** or be marked **unverified**.

## Skill index (16)

| Skill | Primary owner |
|-------|----------------|
| executive-brief | project-manager |
| org-heartbeat | project-manager |
| delegate-intel | project-manager |
| gray-sweepstakes-scan | gray-market-specialist |
| skill-game-mechanics-review | gray-market-specialist |
| regulated-market-radar | regulated-igaming-analyst |
| operator-landscape | regulated-igaming-analyst |
| jurisdiction-risk-memo | legal-compliance-analyst |
| metrics-pipeline | data-engineer |
| competitor-data-ingest | data-engineer |
| internet-intel-sweep | osint-research-analyst |
| source-vetting | osint-research-analyst |
| intel-report-edit | content-editor |
| newsletter-compile | content-editor |
| website-update | fullstack-web-developer |
| site-scaffold-extend | fullstack-web-developer |
