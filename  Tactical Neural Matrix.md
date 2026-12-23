# Claude context — Titan Matic / Tactical Neural Matrix

## Project identity

- Android application, package ID `org.tdn.tacticalneuralmatrix`.
- Python/Kivy, Android ARM64, Buildozer and GitHub Actions.
- Product goal: professional dark trading-terminal UI with modular market connector health, TECH pattern observations and risk guard.
- Handoff folder: `/home/ubuntu/titan_matic_handoff/`.
- **No source repository was provided or found for this handoff.** These files are standalone additions. They are not integrated into an app checkout.

## Hard constraints

1. Preserve existing application source. Do not replace, truncate, regenerate or reformat the existing `main.py` (reported as 4,393 lines) or any of the 28 existing modules.
2. Do not remove, rename or alter behavior of `ANALYST`, `RISK`, `CHALLENGER`, Discipline Guard, LEARN, TECH or existing voice features.
3. Do not modify `.github/workflows/build.yml` or `buildozer.spec`.
4. Do not add `.env`, API keys, credentials, fake market data, mocked live quotes or fabricated candles to production code.
5. Do not guess APIs for `command_daemon.py`, `gemini_brain.py`, or any other module. Read actual definitions and call sites first. If the expected voice entry point is absent or ambiguous, stop and ask for the real interface.
6. Default behavior is `OFFLINE / NO LIVE DATA` and `WAIT / NO-ACTION`. No auto-trading and no order-submission code in this handoff. A future broker execution path must be separate and require explicit per-action manual confirmation plus an independent risk pass.
7. Prefer adding new files and narrowly scoped imports. Do not integrate any file until repository Python version, imports, naming, and tests are understood.
8. Avoid `(1)` duplicate files and avoid copying secrets or private environment files.

## Required preflight when repository becomes available

Before any write:

- Confirm repository root and active branch. Save `git status --short` and do not overwrite uncommitted user changes.
- Inventory source files. Confirm actual line count and hash of `main.py`; record all 28 reported modules by path and hash.
- Search and map imports/classes/functions for the three agents, Discipline Guard, LEARN, TECH and voice. Record all existing UI screens and navigation entry points.
- Read the real Kivy/Python versions and current test/build commands. Do not infer imports or API signatures from filenames.
- Confirm the target destination for these standalone handoff files. The present handoff directory is not the app repo.

## Integration protocol

1. Start with the standalone files here. Run syntax/import tests without app side effects.
2. Add new UI/adapter modules alongside existing source, preserving package structure. Keep local imports compatible with Android packaging.
3. Integrate through the smallest additive screen registration/handler hook. Do not duplicate app initialization or rewrite `main.py`.
4. Reuse only verified voice handlers and verified TECH/risk hooks. Do not create speculative daemon/brain calls.
5. Keep provider adapters unconfigured by default. Health checks may report status but must not send orders.
6. Run existing tests and new tests, then Android ARM64 build using the current unchanged config.
7. Review the full diff and prove that existing source files, protected functions/classes, build config and secrets were not removed or modified unexpectedly.

## Required final report

State actual repository path and changed-file list. Report tests/build run with results. Compare protected feature inventory and existing file removals against the preflight. If repository-level integration was never possible, say so plainly and make no claim that the app was patched or built.

For a verified patch, use the exact closing line: `Removed Features Check: 0 removed` only if the diff and feature inventory support it. For the current handoff-only package, report that no app repository files were touched; do not imply a repository diff was verified.

## Handoff file map

- `MASTER_BLUEPRINT.md` and `MASTER_BLUEPRINT.pdf`: architecture, UI, safety, acceptance criteria and implementation sequence.
- `UI_SPEC.md`: Kivy-friendly screen behavior and interaction detail.
- `CONNECTOR_CONTRACT.md`: provider-neutral market-health/data contract and offline behavior.
- `RISK_RULES.json`: machine-readable threshold defaults.
- `theme.py`, `connector_contract.py`, `risk_rules.py`: dependency-light additive modules, not yet imported by the app.
- `assets/NotoSansDevanagari-Regular.ttf`, `assets/OFL.txt`: Devanagari font and license for Hindi UI/document rendering.