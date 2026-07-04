# Workflow Operations Console Design

## Purpose

The dashboard is an operator console for project-level workflow orchestration. It keeps milestones as the planning source of truth and layers live workflow execution, approvals, evidence, runtime health, and launch controls around them.

## Information Architecture

- Project directory: scan projects by active, completed, and failed run counts.
- Selected project: show current milestone insight, a compact milestone map, a selectable milestone rail, dependencies, gates, and selected milestone detail.
- Approval inbox: surface waiting gates from milestone and workflow state.
- Recent runs: show live run status, current phase, and cost/history context.
- Task detail: keep the existing run drill-down for phase output, history, approvals, rollback, and runtime status.

## Product Feel

The console should feel like an operations room for repeated daily use: calm, legible, dense where data needs scanning, and restrained in its ornament. It should not feel like a generic dark SaaS demo. Priority is visible through type scale, surface weight, and muted operational color, not through oversized cards or bright gradients.

## Layout

The first viewport uses a dense operations grid: project directory on the left, selected project detail in the center, and operator queues on the right. The selected project panel keeps orientation and detail separate: the map shows every milestone at a glance, the rail selects a milestone, and the inspector expands only the selected milestone. Existing launch controls, runtime health, activity, active tasks, and completed tasks remain on the page as operational panels.

## Tokens

- Background: `--bg` #11120f, `--bg-elevated` #151712
- Surface: `--surface` #191b16, `--surface-raised` #20231d, `--surface-muted` #141611, `--surface-soft` #26291f
- Border: `--border` #303329, `--border-strong` #424735, `--border-hover` #60704d
- Text: `--text` #d9dccf, `--text-strong` #f3f1e8, `--text-muted` #aeb4a3, `--text-dim` #777d6e, `--text-faint` #575d4e
- Status: `--success` #7fb88d, `--warning` #c9a767, `--danger` #d97872, `--accent` #83b6aa
- Accent support: `--accent-soft`, `--success-soft`, `--warning-soft`, `--danger-soft`
- Radius: `--radius-sm` 6px, `--radius-md` 10px, `--radius-lg` 14px
- Spacing: `--space-1` through `--space-7`
- Type: body uses a system operations stack; numeric and path data use `--font-mono`
- Depth: panels use tonal shift plus one border, not heavy floating shadows

## Interaction

Clicking a project selects it in place. Clicking an existing task card still opens the task detail view. Approval actions stay on the existing task detail route; the console inbox is a read-only queue that points operators to the active gate.

Interactive elements use visible focus rings, 160-220ms transform/opacity/background transitions, and subtle press feedback. Loading and error states remain inline in the panel where the action occurred.

## Components

- Shell: a constrained `--page-max` width with a masthead and three-column operations grid.
- Panel: `.project-directory`, `.selected-project`, `.operator-queue`, `.launch-panel`, `.runtime-card`, `.card`, `.side-panel`.
- Metric: `.insight-card`, `.summary-card`, and project count chips.
- Milestone map: `.milestone-map`, `.milestone-track`, and `.milestone-dot` show every milestone without expanding them all.
- Milestone rail: `.milestone-list` and `.milestone-button` provide compact selectable milestone cards.
- Inspector: `.milestone-inspector` with `.detail-section` tiles for phases, gates, evidence, and source paths.

## Accessibility

The console uses semantic headings, visible labels for form controls, keyboard-focusable buttons, readable status text, and responsive grid collapse for narrow viewports.

## Constraints

Do not replace the milestone system. The dashboard may read milestone files and runtime state, but milestone planning, execution, status, review, and archive remain owned by the milestone workflow.

## Provenance

Formalized by Open Design from candidate 602c3e4c-0953-4e44-a412-ead0ebe6bacb.
