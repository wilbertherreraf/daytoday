# AGENTS.md

## Current state
- This repository is documentation-only: it contains two Spanish product specs under `docs/specs/` and no code, manifests, build/test/lint setup, dependencies, or CI.
- Unless the task explicitly asks for implementation, stay at the product/conceptual level. Do not invent a stack, architecture, UI, schema, or commands.
- Write product documentation in Spanish and preserve the specs' domain terms.

## Sources of truth
- `docs/specs/especificacion-del-problema-daytoday.md`: frozen problem-space baseline and product pillars for "Mi Día a Día".
- `docs/specs/especificacion-de-la-solucion-daytoday.md`: solution stage, MVP scope, week modes, daily flow, return protocol, and success signals.
- No technical stack has been selected; both specs are explicitly non-technical.

## Product invariants to preserve
- The MVP covers money, tasks, and study: shared context behind the scenes, visually separated areas, and alerts only for real conflicts.
- Week modes (`normal`, `cargada`, `contención`) adjust the operating band; they never rewrite history or erase accumulated progress.
- "Empezar desde hoy" preserves the recurring template and study marker without reconstructing the past.
- Anti-guilt rules: no red walls, punitive streaks, or backlog debt for missed days; partial capture is valid.
- Keep out of MVP scope: bank/calendar/platform sync, advanced analytics or multi-year projections, gamification, collaboration/social, and predictive or autonomous assistance.

## Working here
- Mark proposals as MVP vs. deferred using the "Regla de corte" in the solution spec.
- No automated checks exist yet; verify changes against both specs and say what was checked. Add tooling only when the task requires it.
- Update this file once real code, commands, or tooling are introduced.
