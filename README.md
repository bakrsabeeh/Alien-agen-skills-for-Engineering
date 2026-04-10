# Alien Agent Skills for Engineering

A comprehensive, open collection of Agent Skills for software engineering excellence. These skills teach the discipline of building, reviewing, debugging, securing, and operating production software systems — at the level of a senior software engineer.

## What is This?

Agent Skills are structured instructions that AI agents load to gain domain expertise. This collection covers the full software engineering lifecycle: from system design through incident response. Each skill provides non-obvious, actionable guidance with clear decision criteria and experience-derived failure modes.

These skills follow the [Agent Skills specification](https://agentskills.io/specification.md) and work with Claude Code, Cursor, GitHub Copilot, or any agent platform that supports custom instructions.

## Skills Overview

### Foundational Design

| Skill | Description |
|---|---|
| [system-design](skills/system-design/) | Design scalable, reliable systems. CAP theorem, data storage selection, distributed systems patterns, capacity planning. |
| [api-design](skills/api-design/) | Design clean, backwards-compatible APIs. REST vs GraphQL vs gRPC, versioning, error contracts, idempotency. |

### Quality Engineering

| Skill | Description |
|---|---|
| [code-review](skills/code-review/) | Conduct effective code reviews. Priority order, what to block on, how to communicate feedback that improves code. |
| [testing-strategy](skills/testing-strategy/) | Build test suites that provide real confidence. Test pyramid, integration without mocks, TDD, flakiness elimination. |
| [debugging-methodology](skills/debugging-methodology/) | Debug systematically, not randomly. Reproduce → observe → hypothesize → test → root cause. |

### Operational Excellence

| Skill | Description |
|---|---|
| [performance-engineering](skills/performance-engineering/) | Measure before you optimize. Profiling, bottleneck identification, load testing, capacity planning. |
| [security-engineering](skills/security-engineering/) | Build secure systems by design. Threat modeling, OWASP Top 10, secrets management, secure defaults. |
| [incident-response](skills/incident-response/) | Respond to production failures systematically. Detect → contain → diagnose → resolve → postmortem. |

## Design Philosophy

### Explicit Trade-offs Over Hidden Defaults

Every design decision accepts trade-offs. Good engineering names the trade-off explicitly rather than discovering it under load. Every skill in this collection describes not just what to do, but what you are giving up by doing it.

### Measure Before You Act

Intuition is a starting point, not a conclusion. Performance engineering, capacity planning, and debugging all begin with measurement. Optimizing without measuring targets the wrong bottleneck.

### Systems Degrade in Predictable Ways

Distributed systems fail in well-understood patterns. Context windows fill predictably. Security vulnerabilities cluster around the same ten categories. Learning the failure modes before encountering them in production is the highest-leverage investment an engineer can make.

### The Gotchas Section

Every skill in this collection includes a **Gotchas** section with at least five experience-derived failure modes. This is the highest-signal content — the things that are not in the documentation, only in the scars.

## Installation

### Claude Code (Plugin Marketplace)

```
/plugin marketplace add bakrsabeeh/Alien-agen-skills-for-Engineering
/plugin install alien-engineering@alien-engineering-marketplace
```

### Manual (Any Agent)

Clone and point your agent at the `skills/` directory:

```bash
git clone https://github.com/bakrsabeeh/Alien-agen-skills-for-Engineering.git ~/.claude/skills/alien-engineering
```

### Individual Skills

Copy a single skill into your project:

```bash
mkdir -p .claude/skills
curl -o .claude/skills/system-design.md \
  https://raw.githubusercontent.com/bakrsabeeh/Alien-agen-skills-for-Engineering/main/skills/system-design/SKILL.md
```

Available skills: `system-design`, `api-design`, `code-review`, `testing-strategy`, `debugging-methodology`, `performance-engineering`, `security-engineering`, `incident-response`

## Skill Triggers

| Skill | Triggers On |
|---|---|
| `system-design` | "design a system", "evaluate architecture", "scale this service", "choose a database" |
| `api-design` | "design an API", "review this API", "REST vs GraphQL", "version this API" |
| `code-review` | "review this code", "give feedback on this PR", "is this merge-ready" |
| `testing-strategy` | "how should I test this", "what tests should I write", "TDD", "flaky tests" |
| `debugging-methodology` | "I have a bug", "help me debug", "works locally not in production" |
| `performance-engineering` | "this is too slow", "profile this", "p99 is too high", "optimize this" |
| `security-engineering` | "is this secure", "threat model", "SQL injection", "secrets management" |
| `incident-response` | "production is down", "we have an incident", "write a postmortem" |

## Integration Between Skills

Skills are designed to work together. Common combinations:

- **System design → API design → Security**: design the system, define its interfaces, threat model the result
- **Code review → Testing strategy → Debugging**: review tests as part of every PR; use the test suite as the entry point to debugging
- **Performance engineering → Incident response**: production latency spikes are incidents; profile to find the bottleneck
- **Debugging methodology → Incident response**: diagnosis phase of an incident applies the full debugging loop

## Structure

Each skill follows the Agent Skills specification:

```
skill-name/
├── SKILL.md              # Required: instructions + frontmatter (name, description)
├── references/           # Optional: detailed docs loaded on demand
└── scripts/              # Optional: illustrative code and tools
```

See the [template](template/) for the canonical skill structure.

## Contributing

Contributions are welcome. When adding a skill:

1. Copy `template/SKILL.md` to `skills/<skill-name>/SKILL.md`
2. Follow the naming rules: lowercase, hyphens only, matches directory name
3. Keep `SKILL.md` under 500 lines — move detail to `references/`
4. Include a **Gotchas** section with at least 5 failure modes
5. Add integration references to related skills
6. Update this README and the manifests

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full guidelines.

## License

MIT — fork it, adapt it, build on it.
