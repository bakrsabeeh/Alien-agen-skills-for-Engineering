# Contributing

Contributions are welcome — new skills, improvements to existing skills, and additional references or scripts.

## Adding a New Skill

### 1. Choose a name

- Lowercase letters, numbers, and hyphens only
- Cannot start or end with a hyphen
- No consecutive hyphens (`--`)
- Must describe the engineering discipline clearly

Valid: `distributed-tracing`, `database-migrations`, `ci-cd-design`

### 2. Create the skill directory

```bash
mkdir -p skills/<skill-name>/{references,scripts}
cp template/SKILL.md skills/<skill-name>/SKILL.md
```

### 3. Fill in the frontmatter

```yaml
---
name: skill-name          # Must match directory name exactly
description: Use when...  # Include trigger phrases. 1-1024 chars.
---
```

### 4. Write the content

Quality bar for this collection:
- **Non-obvious**: does this teach something a senior engineer might not know?
- **Actionable**: does this provide decision criteria, not just "it depends"?
- **Gotchas**: at least 5 experience-derived failure modes
- **Integrated**: references at least 2 other skills in the collection
- **Under 500 lines**: move detail to `references/` if needed

### 5. Update manifests

- `README.md` — add to the Skills Overview table and Skill Triggers table
- `.claude-plugin/marketplace.json` — add to skills list
- `.plugin/plugin.json` — add to skills list
- Root `SKILL.md` — add to skill map

## Improving an Existing Skill

- Add missing gotchas or common failure modes
- Add a reference document for detail that pushes the SKILL.md over 500 lines
- Add an illustrative script

## Pull Request Checklist

- [ ] `name` field matches directory name exactly
- [ ] `name` follows naming rules (lowercase, hyphens, no `--`)
- [ ] `description` is 1-1024 chars with trigger phrases
- [ ] `SKILL.md` is under 500 lines
- [ ] Gotchas section has at least 5 failure modes
- [ ] Integration section references related skills
- [ ] README, marketplace.json, and plugin.json updated (if new skill)
- [ ] No sensitive data or credentials

## Commit Style

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat: add distributed-tracing skill`
- `fix: improve gotchas in security-engineering`
- `docs: update README with new skill triggers`
