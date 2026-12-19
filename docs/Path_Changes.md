# Repository organization and path changes

This maintenance-only reorganization separates documentation, archived evidence, and utilities while retaining executable research packages and frozen checkpoints at their original paths. It does not change experiments, model weights or measured results.

| Original path | New published location |
|---|---|
| Final paper | [docs/reports](reports/) |
| Codebase Rosetta | [docs/reference](reference/) |
| Inventory, evidence ZIP, tree snapshot | [docs/evidence](evidence/) |
| Historical runbook | [docs/runbooks](runbooks/) |
| Historical README.txt | [archive/notes](../archive/notes/) |
| Tracked historical parallel logs | [archive/parallel_logs](../archive/parallel_logs/) |
| PPO smoke test | [tools/smoke_tests](../tools/smoke_tests/) |
| Fallback diagnostic | [tools/evaluate_fallback_emergence.py](../tools/evaluate_fallback_emergence.py) |
| Historical LiDAR endpoint runner | [tools/rerun_historical_lidar_endpoints.ps1](../tools/rerun_historical_lidar_endpoints.ps1) |

Run commands from the repository root:

    python -m tools.evaluate_fallback_emergence --help
    python tools/smoke_tests/ppo_smoke.py
    powershell -File tools/rerun_historical_lidar_endpoints.ps1

The smoke command performs training; it is not an offline syntax check. Scripts still create fresh runtime outputs under the ignored original parallel_logs/ and results/ paths. The archived B10 helper accepts the moved prior CSV if the live-run CSV is absent. Frozen source snapshots, historical logs and manifests retain their original text and hashes; their old paths identify the layout at recording time, not current navigation links.

Agent folders, learning-curve packages, expanded seed queues (exp20, exp20v2, exp20v3), exploratory packages and frozen model paths are deliberately stable. They contain cross-imports, package-integrity fingerprints and root-relative launch logic. Moving them would require a dedicated tested code refactor, not a documentation-only rename.

The complete pre-cleanup structure is preserved in Git commit e0b837f25588fb1392ae3c9909699b27be148ab6. For a historical command that depends on its original relative layout, a separate checkout is available:

    git worktree add --detach ../MetaDrive-original e0b837f25588fb1392ae3c9909699b27be148ab6

The historical hash-gated scripts may still require their original local checkpoints, environment and source setup. A path audit is not a new reproduction run.


## Verification results

- Checked all previously resolving Markdown link destinations against their intended moved locations. Post-move traversal found zero newly unresolved relative links.
- Verified that 622 relocated files retained their original bytes before link rebasing; the moved PDFs, ZIPs, archived logs, smoke-test script and diagnostic scripts remained byte-identical.
- Parsed the Python source of the moved diagnostic and smoke test and both changed/moved PowerShell launchers. Using the existing Windows MetaDrive Python environment, the relocated fallback diagnostic and Agent A/B/C training entry points all returned exit code 0 with --help. No training was launched.
- Verified the archived prior-sweep CSV exists at the new path used by the fallback.
- Recalculated the archived 20-seed final-model success means (B 50.9%, C 19.0%).
- Confirmed the frozen checkpoints, primary agent implementations and existing exploratory package files are unmodified.

Operational replay of the original simulations was not performed; dependency checks and arithmetic replay do not establish full experiment reproducibility.
