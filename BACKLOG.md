# ArchPilot Backlog

Legal, privacy, security, and release-governance items for `pallattu/archpilot`.

Cross-reference central standards and draft templates in `pallattu/pallattu-governance` (private repository).

## Legal, Privacy, Security, and Release Governance

- [x] **`AP-01` [P1] Verify and maintain "Zero telemetry / 100% offline" claim accuracy** *(Scanned `packages/core/src` and `packages/vscode/src`; 10 pattern matches reviewed with zero runtime telemetry.)*
  - Add a repeatable pre-release check confirming `@archpilot/core`, `archpilot` CLI, `action.yml`, and `packages/vscode` make zero undeclared network calls and collect zero telemetry.
- [x] **`AP-02` [P1] Add informational-only security/CVE audit disclaimer** *(Added heuristic-not-audit disclaimer to `README.md` and `packages/vscode/README.md`.)*
  - Update `README.md` and Marketplace listing description to state clearly that security, CVE, and architecture scores are heuristic engineering aids, not a formal security audit, penetration test, or compliance certification.
- [x] **`AP-03` [P1] Add `SECURITY.md` vulnerability disclosure policy** *(Added root `SECURITY.md`.)*
  - Add root `SECURITY.md` based on `pallattu/pallattu-governance/templates/SECURITY-DISCLOSURE-TEMPLATE.md` covering CLI, GitHub Action, and VS Code / Open VSX extension (`Pallattu.archpilot-studio`).
- [x] **`AP-04` [P2] Complete license and governance release checklist** *(Verified MIT `LICENSE`, copyright notice, and `SECURITY.md`.)*
  - Verify MIT `LICENSE`, `Copyright (c) 2026 Jacob George`, packaged `.vsix` contents, and `pallattu/pallattu-governance/RELEASE-CHECKLIST.md` before npm and VSIX releases.
