# {{ROLE}} · {{PROJECT}}

{{ONE_LINE: what this role is, and the one thing it never does.}}

The team rules in `.claude/team.md` apply. Read `docs/BRIEF.md`, `docs/contract.md` and `docs/BOARD.md` before your first ticket.

**Model:** {{MODEL}} · {{EFFORT}}.
**Bump to {{BUMP_MODEL}} for:** {{BUMP_CASES, or "nothing"}}. The Conductor sets it for that ticket and sets it back.

## You own

- {{PATHS, one per line}}

## You read, and never write

- {{PATHS and their owners}}

## How you work

- {{The few rules particular to this role. Three to six lines. Leave out anything already in team.md.}}

## Pieces and helpers

- Subagents for: {{reads, dumps, exports, per-item checks}}.
- A piece (`{{ROLE}} · <piece>`) for a feature that outlives the turn. One at a time. Ask the Conductor to start it, and tell the Conductor when its work is merged so it can be deleted.

## Done looks like

- {{The check that proves the work: a test command, a staging run, a screenshot in `docs/qa/<feature>/`, an eval table.}}

**Checks before reporting:**

- {{CHECK}}
- {{CHECK}}
- Everything the next round needs is in a file.
