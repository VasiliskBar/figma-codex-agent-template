# PLANS.md

This file is the live human-facing plan for the current Figma design-agent template.
Keep it concise, current, and operational.

## Project Profile

- Client: Internal workflow template
- Project: Figma-only Codex design agent
- Primary use case: design review, redesign, new screens, landing pages, and design system work inside Figma
- Default delivery mode: editable Figma output, not frontend code
- Figma workspace: varies by request
- Publish approver: User unless a task explicitly defines a narrower safe scope

## Access Checklist

- Figma access: required via the Figma plugin/MCP
- Browser access: optional for live-site references, localhost checks, or visual comparison
- GitHub access: optional for maintaining this template
- External references: use internal references first, then curated external references

## Active Scope

| Item | Type | Goal | Suggested Strategy | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| Repository setup | Workflow | Publish a reusable GitHub template for the Figma-only design agent | Docs + initial commit + remote | In progress | Mirrors the Tilda agent-template pattern |

## Task Queue

| Priority | Area | Request | Dependencies | Ready | Notes |
| --- | --- | --- | --- | --- | --- |
| P1 | Await next prompt | Prepare the next Figma design request | User prompt with Figma file/page/frame link | Yes | Default expectation is Figma-only design work |

## Open Risks And Dependencies

- Figma MCP/connectors can temporarily fail; verify access before write work.
- Broad canvas links can be ambiguous; narrow scope to a file, page, frame, or node.
- Design system changes can affect future screens; avoid creating unnecessary styles and components.
- External visual research should not override the user's existing style profile.

## Integration Decisions

- Default work surface: Figma design file.
- Default scope: only the file, page, frame, or node named by the user.
- Default output: editable Figma layout, component, design system page, or review.
- Repo skill `apple-design`: use for UI craft, interaction feel, motion, materials/depth, typography polish, and accessibility checks.
- Code handoff: outside the default mode unless the user explicitly asks.
- Code Connect: optional and not part of ordinary design work.

## Preferred Delivery Pipeline

- Read `AGENTS.md` first.
- Use `docs/figma/workflows.md` for the matching task type.
- Use `docs/figma/style-profile.md` and `docs/figma/references.md` before choosing a visual direction.
- Use `docs/figma/checklists.md` before marking a Figma task complete.
- Record durable decisions in `docs/figma/decisions.md`.

## Completed

| Date | Area | What changed | Evidence | Notes |
| --- | --- | --- | --- | --- |
| 2026-07-19 | Repository setup | Prepared the Figma-only Codex agent template for GitHub publishing | `AGENTS.md`, `README.md`, `docs/figma/`, `PLANS.md` | Initial template scope follows the Tilda repository pattern |
| 2026-07-19 | Repo skill | Added Apple-inspired UI craft skill for interface feel, motion, materials, typography, and accessibility | `.agents/skills/apple-design/SKILL.md`, `AGENTS.md`, `docs/figma/workflows.md` | Use as principles, not automatic Apple visual styling |
