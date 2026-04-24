# teo-engine

The open-source foundation layer of [TheEngOrg](https://github.com/wonton-web-works/theengorg-enterprise) — a self-contained corpus of agent role definitions, skill workflows, shared orchestration protocols, composition profiles, and the orchestration loader that makes them runnable inside any MCP/SKILL-capable host. TEO-ENGINE is the layer that TEO-FOR-CLAUDE, TEO-FOR-GEMINI, and TEO-CLI all sit on top of, and the only layer with no paid-tier obligations. It is MIT-licensed, contributor-facing, and forever free.

**This is a Phase 0 seed.** The repo currently contains LICENSE and foundational docs only. Phase 1 will copy the extraction-scoped content — 30 agent definitions, 19 skill workflows, 14 shared protocols, and composition profiles — from `theengorg-enterprise` into this repo. No code moves until Phase 1 begins. See [ADR-001](docs/adr/0001-initial-architecture.md) for the architecture decision and phased extraction rationale.

## Relationship to TheEngOrg Enterprise

| Surface | Repo | Tier |
|---|---|---|
| Agent roles, skills, shared protocols, composition profiles | `wonton-web-works/teo-engine` (this repo) | Community — MIT, free forever |
| Storage layer, control plane, signing infrastructure, partner-ship wrappers, enterprise mechanical tooling | `wonton-web-works/theengorg-enterprise` | Enterprise |

Community-tier installs file issues here. Enterprise-tier installs file issues to `wonton-web-works/theengorg-enterprise`. If you are unsure which tier you are on, check the `LICENSE-TIER` file installed by `teo-init` in your project root.

## Status

Phase 0 — seed only. Content extraction tracked in `wonton-web-works/theengorg-enterprise`.

## License

MIT — see [LICENSE](LICENSE).
