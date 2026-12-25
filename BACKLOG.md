# ArchPilot Backlog

Legal, privacy, security, and release-governance items for `pallattu/archpilot`.

Cross-reference central standards and draft templates in `pallattu/pallattu-governance` (private repository).

## Legal, Privacy, Security, and Release Governance

- [ ] **`AP-01` [P1] Verify and maintain "Zero telemetry / 100% offline" claim accuracy**
  - Add a repeatable pre-release check confirming `@archpilot/core`, `archpilot` CLI, `action.yml`, and `packages/vscode` make zero undeclared network calls and collect zero telemetry.
- [ ] **`AP-02` [P1] Add informational-only security/CVE audit disclaimer**
  - Update `README.md` and Marketplace listing description to state clearly that security, CVE, and architecture scores are heuristic engineering aids, not a formal security audit, penetration test, or compliance certification.
- [ ] **`AP-03` [P1] Add `SECURITY.md` vulnerability disclosure policy**
  - Add root `SECURITY.md` based on `pallattu/pallattu-governance/templates/SECURITY-DISCLOSURE-TEMPLATE.md` covering CLI, GitHub Action, and VS Code / Open VSX extension (`Pallattu.archpilot-studio`).
- [ ] **`AP-04` [P2] Complete license and governance release checklist**
  - Verify MIT `LICENSE`, `Copyright (c) 2026 Jacob George`, packaged `.vsix` contents, and `pallattu/pallattu-governance/RELEASE-CHECKLIST.md` before npm and VSIX releases.
