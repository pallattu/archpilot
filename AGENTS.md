# AGENTS.md: ArchPilot

## Overview
ArchPilot is a deterministic architecture guardrail and AI-readiness auditing engine distributed as a VS Code / Open VSX extension and CLI.

## Commands
- `npm run build`: Build `@archpilot/core`, `archpilot` CLI, and `archpilot-vscode` extension.
- `npm run test`: Run unit tests for `@archpilot/core`.
- `npm run typecheck`: Run TypeScript strict type checking across all workspaces.
- `npm run audit:self`: Run ArchPilot against this repository.

## Repository Layout
- `packages/core/src/audit.ts`: Core audit orchestrator and scoring engine (zero VS Code/CLI dependencies).
- `packages/cli/src/index.ts`: CLI entry point (`npx archpilot`).
- `packages/vscode/src/extension.ts`: VS Code & Open VSX extension wrapper.

## Architecture Guardrails
- `packages/core` must remain pure Node/TypeScript with **zero** dependencies on `vscode`, `packages/cli`, or `packages/vscode` (enforced by `archpilot.json`).
- Keep checks fast, deterministic, and offline-first (no required API keys).
- Always run `npm run build`, `npm run typecheck`, and `npm run test` before finishing changes.

## Legal, Privacy, Security, and Release Governance

Cross-reference central governance standards in `pallattu/pallattu-governance` (private repository).

- **Assess impact on feature changes:** Whenever introducing or modifying features that affect data collection, logs, cookies, OAuth/auth, AI or external APIs, third-party dependencies, bundled fonts/icons/assets, hosted endpoints, UI legal copy, or network/system privileges, assess the privacy, security, licensing, and legal implications before merging.
- **Brand and operator accuracy:** Keep brand separation between **Pallattu** (`pallattu.dev`, open-source software and technology projects) and **Kootayma** (`kootayma.com`, Christian community applications). Both are personal, noncommercial initiatives operated by Jacob George, not registered legal entities (never describe either as an LLC, corporation, or registered nonprofit).
- **Strict constraints:** Preserve existing licenses and copyright notices verbatim. Do not introduce monetization, advertisements, or donations. Do not introduce inaccurate privacy claims. Verify legal and privacy documentation for accuracy against runtime behavior before publishing.
- **Pre-release verification:** Before cutting a release or deploying user-facing changes, verify legal, privacy, security, and licensing documentation against `RELEASE-CHECKLIST.md` in `pallattu/pallattu-governance`.
- **Repository note:** Preserve MIT licensing and strict offline/zero-telemetry behavior. Update privacy claims immediately if any optional network feature is ever proposed.
