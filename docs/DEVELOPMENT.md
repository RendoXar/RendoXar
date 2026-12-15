# Development and acceptance

Applies across RendoXar, with each repository's own build and publication contract taking precedence. This document consolidates the working process; it does not change application behavior or introduce automation.

## One task, one bounded delivery
1. Establish the user problem, approved scope, constraints and acceptance criteria. For a new design settle workflow before implementation.
2. Inspect the affected code and relevant tests. Use an isolated branch when publication or regressions are a risk; respect an existing development branch.
3. Implement a coherent work package. Preserve public behavior and data contracts unless change is the task. Avoid unrelated formatting/refactors and version changes.
4. Run existing checks together, plus targeted regression coverage for changed behavior. Collect independent failures in one pass where safe. Do not add a gate midstream simply to raise a subjective score. Prefer local checks when available; use the existing CI for native builds. No routine or paid workflow without approval.
5. Fix evidenced problems in a batch, rerun affected checks and the established final gate. If repeated runs fail due to tooling or environment, diagnose the cause before triggering another. Do not require a separate audit document or commit for each run.
6. Stop when acceptance criteria pass. Record commit, relevant test/build result, practical verification and actual remaining limitations once in the product entry/status or a linked existing audit. Native behavior is not established by headless tests alone.
7. Release only with explicit user approval using the existing release/deployment workflow. Document success separately from a draft. Documentation-only updates do not need a version bump.

## Git and documentation
- One meaningful commit per coherent work package where practical; do not sacrifice recoverability or reviewability to a numerical commit target.
- Keep public README for users. Root AGENTS.md is the short current developer entry; link details rather than copying them. Add a separate current specification only if needed.
- Historical audits, superseded designs and past release evidence remain accessible, not mandatory startup reading. Preserve existing links and published content.
- Shared standards have one canonical home in this repository. Product-specific exceptions, versioned evidence and build instructions remain with the product. Do not silently downgrade safety requirements.
- Never read or transmit credentials. Do not alter unrelated local originals, private content, hosting data or recovery files.
- Keep the handoff compact: target repo/branch, relevant version, current objective, constraints, evidence and next action. No chat transcript required.

## Acceptance by task
Documentation: check factual consistency, paths/links and scope; no unnecessary application build. Code: relevant existing regression checks and build for changed target. UI: actual affected workflow and supported window/language states as needed. Updater or destructive file changes: relevant isolated safety/recovery checks from the shared standard. Website: existing deployment gate, never bypass it. A failure remains open until verified or explicitly deferred; do not disguise it as a pass.
