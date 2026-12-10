**Parked since 2026-12-09.** Don't start new work here, and leave its branches as they are. ktchn is no longer the system being built. Its parts (sandbox, review, run state machine, ledger, clone and handoff) get copied into the new system in the Home repo's project list when it needs them, and this repo stays as the reference.

ktchn is a system for agentic development. The owner hands over jobs, agents carry them out in sandboxes with only the context the kitchen gives them, and every result is reviewed before it counts as done. [README.md](README.md) says what it is for. It is a single TypeScript package on Node, managed with pnpm.

## Ground rules

- Use the terms in [GLOSSARY.md](GLOSSARY.md) exactly. Don't invent synonyms in code, comments or docs.
- Settled architecture lives in [docs/adr/](docs/adr/). Follow it; propose a new ADR rather than working around one.

## Checks

Run these before calling work done; CI runs the same set:

- `pnpm format:check`
- `pnpm lint`
- `pnpm types:check`
- `pnpm knip` (unused files, exports and dependencies; delete rather than ignore)
- `pnpm test`

The pre-commit hook (lefthook) formats, lints, typechecks, runs tests and scans staged files for secrets. Don't bypass it with `--no-verify`; fix the finding.
