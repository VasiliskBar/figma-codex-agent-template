# Source Index

`last_verified: 2026-07-19`

This file lists official sources to check before risky, time-sensitive, or connector-dependent work.

## Figma

| Topic | Source | When To Consult |
| --- | --- | --- |
| Help Center | [Figma Help Center](https://help.figma.com/) | General editor behavior, sharing, permissions, exports |
| Dev Mode | [Guide to Dev Mode](https://help.figma.com/hc/en-us/articles/15023124644247-Guide-to-Dev-Mode) | Handoff, inspect workflows, seats, access |
| Variables | [Create and manage variables](https://help.figma.com/hc/en-us/articles/15339657135383-Create-and-manage-variables) | Design system variables, modes, tokens |
| Components | [Create components to reuse in designs](https://help.figma.com/hc/en-us/articles/360038662654-Create-components-to-reuse-in-designs) | Component structure, variants, reusable UI |
| Styles | [Create and apply styles](https://help.figma.com/hc/en-us/articles/360039238753-Create-and-apply-styles) | Typography, color, effects, reusable foundations |
| Figma API | [Figma Developer Documentation](https://www.figma.com/developers/api) | API behavior, tokens, file access |
| Plugin API | [Figma Plugin API](https://www.figma.com/plugin-docs/) | Plugin-side node creation and editing behavior |

## Codex

| Topic | Source | When To Consult |
| --- | --- | --- |
| Repo instructions | [AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md) | Project-level instructions and repo operating model |
| MCP | [Codex MCP](https://developers.openai.com/codex/mcp) | Connector setup and tool behavior |
| Skills | [Codex Skills](https://developers.openai.com/codex/skills) | Creating or refining reusable workflow skills |
| Plugins | [Codex Plugins](https://developers.openai.com/codex/plugins/build) | Packaging skills and MCP setup for team reuse |

## Re-check On The Day Of Work

- Figma sharing, Dev Mode, and permissions if access fails.
- Figma variables/components behavior before large design system edits.
- Codex MCP or plugin behavior if the task depends on a specific connector.
- Any official source linked from `docs/figma/setup.md` before changing setup instructions.
