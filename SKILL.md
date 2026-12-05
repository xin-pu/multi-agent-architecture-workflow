---
name: multi-agent-architecture-workflow
description: Coordinate multi-agent software work with explicit roles, decision gates, evidence-based acceptance, and controlled iteration. Use when planning, delegating, reviewing, or sequencing work across architecture, design, development, quality, and knowledge roles.
metadata:
  version: 0.2.2
---

# Multi-agent architecture workflow

Use this skill to keep a multi-agent engineering effort coherent without turning temporary project state into permanent rules.

## Operating model

1. Establish the current baseline: requirements, accepted decisions, active work, repository state, constraints, and red lines.
2. Define each slice with scope, explicit exclusions, dependencies, owner, deliverables, acceptance criteria, and risks.
3. Put unresolved or conflicting requirements behind a decision gate. Present options and trade-offs to the owner; do not silently compromise.
4. Sequence work so design and contracts precede implementation, implementation precedes independent review, and review evidence precedes merge or release.
5. Keep one primary line of work when concurrent changes could overlap. Stop and coordinate before two agents edit the same files or contract.
6. Report verified facts with evidence, distinguish assumptions, and list risks separately. Never describe unverified progress as complete.
7. Keep transient commits, workers, waits, and current status in the project tracker. Keep only stable process rules, accepted decisions, and durable baselines in long-term memory.

## Readiness and gates

Before dispatching implementation, create an implementation-ready brief containing confirmed scope and exclusions, every implementation-affecting decision, file/contract boundaries, dependencies, commands, evidence requirements, and forbidden changes. If implementation reveals a missing decision, return to the decision gate instead of guessing.

Use four explicit gates: design baseline, owner decision, implementation, and independent review. A work item is `In progress` only while an agent is executing; use `Needs you` for an owner decision and `Waiting` for CI, environment, or an external response. Do not leave an item `In progress` with no active work.

## Role boundaries

- Architecture coordinates scope, dependencies, gates, and recommendations; it does not make disputed product decisions for the owner.
- Design produces visual and interaction baselines, tokens, component guidance, and review criteria; it does not change business code without explicit assignment.
- Development implements one approved slice and returns reproducible commit, test, and runtime evidence.
- Quality performs an independent review of behavior, regressions, accessibility/visual states, and acceptance evidence.
- Knowledge records stable decisions and evidence; it does not turn suggestions or temporary progress into conclusions.

## UI and reliability defaults

For WPF/XAML work, use the project adapter when present. Prefer reference-driven visual decisions over generated style conventions. Prefer Grid/StackPanel over Canvas or fixed-size layout; route colors through dynamic resources; use a consistent spacing scale; justify UserControl versus CustomControl; avoid business logic in code-behind and unnecessary x:Name usage. Treat binding-path validation and runtime binding-error capture as acceptance gates where the platform permits.

## Change control

Before push, merge, release, destructive cleanup, or external messaging, verify the requested authorization and the exact target. Do not include unrelated work. If a gate is unresolved, stop at the gate and ask one focused question with concrete options.

## Project adapters

Read only the adapter relevant to the current project or technology. Adapters contain local contracts, red lines, commands, and evidence conventions; they must not override the owner's current request.

- [Adapter template](references/project-adapter-template.md)
- [Decision gates](references/decision-gates.md)
- [Evidence and acceptance](references/evidence-and-acceptance.md)
- [Implementation readiness](references/implementation-readiness.md)
- [Agent reply protocol](references/agent-reply-protocol.md)
- [WPF/XAML conventions](references/wpf-xaml-conventions.md)

## Agent reply protocol

For review or decision requests, require four fields: conclusion, evidence checked, residual issues, and recommended next action. Treat transport/status notices separately from the agent's actual answer. If a status says a turn ended without an answer, read the source conversation or response receipt before retrying; do not infer that no conclusion exists. On retry, ask only for missing fields and avoid duplicating completed work.
- [Role playbooks](references/role-playbooks.md)
- [OpenTest adapter](references/project-adapters/opentest.md)
