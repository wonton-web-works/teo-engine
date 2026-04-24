# ADR-001: Initial Architecture — TEO-ENGINE OSS Extraction

**Status:** Accepted
**Date:** 2026-04-24
**Author:** staff-engineer

---

## Context

TheEngOrg Enterprise (`wonton-web-works/theengorg-enterprise`) is a product development team simulation system for Claude Code. It ships a community-distributable layer — agent role definitions, skill workflows, shared orchestration protocols, and composition profiles — that is MIT-licensed and carries no paid-tier obligations. That content has lived inside the enterprise repo alongside the storage layer, control plane, signing infrastructure, and enterprise mechanical tooling.

The CTO's 10-item dependency chain (item #3) calls for extracting the community layer into a standalone public repo before the TEO-FOR-GEMINI spike (item #4) begins. The Gemini adapter needs TEO-ENGINE as a stable dependency to build against. If extraction is deferred, the Gemini adapter must clone the full enterprise repo — wrong license surface, wrong content boundary.

This ADR records the architectural decision made to initiate that extraction. This repo (`wonton-web-works/teo-engine`) is the extraction target.

---

## Decision

1. **Single-package OSS repo** at `wonton-web-works/teo-engine`, public from day 1, MIT license.
2. **Phase 0 (this commit):** Seed repo with LICENSE, README, .gitignore, and this ADR only. No content moves yet. CI must pass on the empty corpus before content lands in Phase 1.
3. **Attribution:** TEO-ENGINE is extracted from `wonton-web-works/theengorg-enterprise`. The enterprise repo remains the authoritative source until Phase 3 (deletion of duplicates) completes. During Phases 1-2, content is intentionally duplicated across both repos to provide a rollback window.
4. **ADR sequence:** TEO-ENGINE starts its own ADR ledger at ADR-001 (this document). Enterprise ADR numbers are not mirrored. A cross-reference table will be maintained in CONTRIBUTING.md (added in Phase 0 or Phase 1).
5. **Consumption pattern:** During Phases 0-1, `theengorg-enterprise` consumes TEO-ENGINE via git submodule at `.teo-engine/`. Steady-state (Phase 4+) is versioned GitHub Release tarballs pinned in the manifest. npm packaging is explicitly out of scope — the content is markdown/YAML, and the file-copy install model TEO-FOR-CLAUDE uses does not benefit from an npm wrapper.

---

## Consequences

- **Phase 1** will copy the extraction-scoped content into this repo: 30 agent role definitions, 19 `mg-*` skill workflows, 14 shared protocols, seed composition profiles, and a `teo-init` bootstrap script. A mandatory grep sweep for enterprise references (block list: `teo-apply-edit`, `teo-create-document`, `teo-key-`, enterprise ADR numbers, `theengorg-enterprise`, `packaging/`) runs before any file is committed.
- **Community-tier ticket routing:** Issues from community-tier installs flow to this repo (`wonton-web-works/teo-engine`). Issues from enterprise-tier installs flow to `wonton-web-works/theengorg-enterprise`. This is surfaced in the README and in the `teo-init` install output.
- **Phase 2** will update `theengorg-enterprise` to resolve `mg-*` skills, agent definitions, and 14 shared protocols from `.teo-engine/.claude/` via the manifest, rather than the enterprise `.claude/` directories. This is the highest-risk phase — manifest path rewriting touches the partner ship pipeline. Full `teo-build-release` diff against the v3.0.x baseline is required before any Phase 2 commit lands.
- **Phase 3** deletes duplicated content from enterprise after Phase 2 QA smoke test passes. This is the point-of-no-return.
- **Phase 4** wires CI/CD: engine releases trigger enterprise rebuild smoke tests. Required before TEO-ENGINE accepts external contributor PRs that could break partner ship.
- **Open decisions deferred to Phase 1:** packaging override format (full-file vs delta-patch) and external contributor readiness gate definition. See plan memo for OD-1 and OD-2.
