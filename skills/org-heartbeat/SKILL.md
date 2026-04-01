---
name: org-heartbeat
description: >
  Health check for the agent company: backlog hygiene, skill usage, stuck work,
  and memory/source discipline reminders.
---

# Org heartbeat

## When to run

- Per schedule in [WORKFLOWS.md](../../WORKFLOWS.md) (e.g. daily or weekly).

## Checklist

- [ ] Any agent blocked >48h? Escalate to CEO narrative.
- [ ] Recent intel: are sources attached for outward-facing claims?
- [ ] `website/` drift: does the site index match latest published reports?
- [ ] Data pipelines: last successful run timestamp documented?
- [ ] Legal sensitivity: any draft missing disclaimers?

## Output

- Short status markdown suitable for repo log or Paperclip activity.
