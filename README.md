# agent-skills

A small collection of skills for personal AI agents, distilled from months of daily use running a real personal assistant: scheduled jobs, spaces/dashboards, connectors, and deliveries that have to be right the first time.

Each skill is a folder with a `SKILL.md` playbook an agent can load when the situation matches. They are written to be agent-agnostic: plain Markdown, no runtime lock-in.

## Skills

### Verification discipline

- **verify_before_act** — Verify the live login barrier, the exact source, the current state behind a time-varying fact, and that a dispatched report holds the deliverable itself, before collecting a credential or reporting a number, a cause, or a finished list.
- **verify_source_before_reporting** — Name the exact source and evidence before reporting; distinguish look-alike files, accounts, and projects instead of reporting from the first match.
- **verify_barrier_before_credential** — Prove a login or credential is actually required (live check first) before asking the user for one.
- **check_account_before_preserving_service** — Before keeping, renewing, or deleting a service, check which account actually owns it and what breaks if it goes away.

### Change safety

- **space_change_safety** — Merge, rebuild, retire, or refresh agent-built spaces/dashboards without losing originals, user state, or linked automation. Dependent inventory and a verified rollback path before any deletion.

### UI craft

- **better-ui** — Polish surfaces and icons with exact values for border radius, optical alignment, shadows, and icon states.
- **better-motion** — Decide what should animate and build it, with exact values for duration, easing, scale, and distance, plus recipes for enter/exit, drag, and layout animation.

## Why these exist

These came out of real failures: a stale document read as current fact, a rebuilt dashboard that lost the original, a report that claimed a list was attached when it wasn't. Each skill is the rule that would have prevented the failure, written so an agent can follow it without the backstory.

## License

MIT
