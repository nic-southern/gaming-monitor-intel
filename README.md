# Gaming Monitor Intel

PaperclipAI agent company for **gaming market intelligence**: sweepstakes / skill / gray-area models, regulated iGaming, OSINT collection, editorial output, and a **website** for publishing intel later.

## Import (Paperclip)

From the repo root (or path to this company package):

```bash
npx paperclipai company import --from .
```

If you keep this as a subdirectory of `paperclipai/companies`, use that path instead.

## Org chart (summary)

| Role | Agent id | Reports to |
|------|------------|------------|
| Project Manager (CEO / orchestrator) | `project-manager` | — |
| Gray market & sweepstakes specialist | `gray-market-specialist` | `project-manager` |
| Regulated iGaming analyst | `regulated-igaming-analyst` | `project-manager` |
| Legal & compliance analyst | `legal-compliance-analyst` | `project-manager` |
| Data engineer / scraper | `data-engineer` | `project-manager` |
| OSINT research analyst | `osint-research-analyst` | `project-manager` |
| Content strategist / editor | `content-editor` | `project-manager` |
| Full-stack web developer | `fullstack-web-developer` | `project-manager` |

```mermaid
flowchart TB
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

## Layout

| Path | Purpose |
|------|---------|
| [COMPANY.md](COMPANY.md) | Company metadata and goals |
| [.paperclip.yaml](.paperclip.yaml) | Paperclip agent adapters |
| [agents/](agents/) | One folder per agent; each has `AGENTS.md` |
| [skills/](skills/) | Workflow skills (`SKILL.md` per skill) |
| [WORKFLOWS.md](WORKFLOWS.md) | Reporting lines, publishing pipeline, heartbeats |
| [website/](website/) | Site scaffold for future publishing |

## Agents (8)

- **project-manager** — Mission, delegation, cadence, cross-team synthesis  
- **gray-market-specialist** — Sweepstakes, social/skill adjacency, mechanics  
- **regulated-igaming-analyst** — Licensed markets, operators, products  
- **legal-compliance-analyst** — Jurisdiction and risk framing (not legal advice)  
- **data-engineer** — Pipelines, structured captures, reproducible metrics  
- **osint-research-analyst** — News, filings, forums, primary sources  
- **content-editor** — Briefs, reports, editorial standards  
- **fullstack-web-developer** — `website/` build, deploy hooks  

## License

MIT — see [LICENSE](LICENSE).
