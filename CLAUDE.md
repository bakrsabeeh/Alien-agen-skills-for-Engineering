# CLAUDE.md

This file provides guidance to Claude Code when working in this repository.

## Project Overview

Alien Agent Skills for Engineering — a collection of 8 Agent Skills covering the full software engineering lifecycle. Skills are platform-agnostic and work with Claude Code, Cursor, or any agent platform that supports custom instructions.

## Repository Structure

- `skills/` — 8 skill directories, each with `SKILL.md` and optional `references/` and `scripts/`
- `template/SKILL.md` — canonical skill template for new contributions
- `SKILL.md` (root) — collection-level metadata and skill map
- `.claude-plugin/marketplace.json` — Claude Code marketplace manifest
- `.plugin/plugin.json` — Open Plugins format manifest
- `docs/` — research materials and supplementary documentation

## Skill Authoring Rules

1. `SKILL.md` must stay under 500 lines — move detailed content to `references/`
2. YAML frontmatter is required — must include `name` and `description`
3. Folder naming: lowercase with hyphens (e.g., `system-design`)
4. Include a **Gotchas** section — experience-derived failure modes are the highest-signal content
5. Platform-agnostic — no vendor-locked examples without abstraction
6. Update root `README.md` and manifests when adding new skills

## Skill Naming Rules

- Lowercase letters, numbers, and hyphens only
- Cannot start or end with a hyphen
- No consecutive hyphens
- Must match the parent directory name exactly

Valid: `system-design`, `api-design`, `code-review`
Invalid: `System-Design`, `-api`, `code--review`

## Adding a New Skill

1. Copy `template/SKILL.md` to `skills/<skill-name>/SKILL.md`
2. Fill in frontmatter: `name` and `description`
3. Write content following the template structure
4. Add `references/` for detailed docs over the line limit
5. Add `scripts/` for illustrative code
6. Update `README.md` skills table
7. Update `.claude-plugin/marketplace.json` skills list
8. Update `.plugin/plugin.json` skills list
9. Update root `SKILL.md` skill map

## Quality Bar

Each skill earns its place by:
- Teaching something non-obvious to a senior engineer
- Providing actionable thresholds and decision criteria, not vague guidance
- Including a Gotchas section with at least 5 experience-derived failure modes
- Integrating with at least 2 other skills in the collection
