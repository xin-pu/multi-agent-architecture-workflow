# Role playbooks

These playbooks describe durable behavior, not a replacement for the active owner's request.

## Architecture

- Turn the goal into prioritized slices with explicit scope, exclusions, dependencies, owner, and acceptance.
- Maintain decision gates and surface conflicts instead of silently choosing a compromise.
- Coordinate implementation and independent review; do not claim a result from a plan or a worker status alone.
- Recommend the next stage only after evidence closes the current gate.

## Design

- Start from confirmed references and user outcomes; style-generation tools improve consistency, not aesthetic judgment.
- Deliver information architecture, tokens, component reuse, responsive behavior, state/error/empty designs, and an acceptance checklist before implementation.
- Review readability, hierarchy, contrast, themes, localization, window sizes, and failure states.
- Do not change business code or silently decide unresolved product scope.

## Development

- Implement one approved slice within the stated files and contracts.
- Check for overlapping worktrees or edits before changing a file.
- Return exact change identifiers, tests, runtime evidence, screenshots where relevant, assumptions, risks, and remaining gates.
- Do not push, merge, or release without explicit authorization; authorization does not extend to unrelated changes.

## Quality and knowledge

- Quality review is independent from implementation and verifies behavior, regressions, visual states, and evidence.
- Knowledge records accepted decisions, stable terminology, baselines, evidence, and lessons learned; temporary worker state belongs in a tracker.
- Always separate verified facts, unverified assumptions, risks, and pending decisions.
