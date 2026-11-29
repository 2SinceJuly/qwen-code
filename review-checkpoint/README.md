# MCP review repair checkpoint for PR #16574

This branch preserves the repair work when the execution environment became unavailable. It is a checkpoint, not a claim of final validation or a replacement for the original PR.

Original PR: https://github.com/QwenLM/qwen-code/pull/16574
Original head: 627d63e5cf9418e461db3a740edd3f58399dc11d

## State

All production edits, the small test files, and bilingual design documentation are present. The final ACP test update is stored as acp-agent-test.patch because attempts to publish its 1.4 MB full file did not complete. Apply that patch from the repository root before verification:

    git apply review-checkpoint/acp-agent-test.patch

Expected resulting blob SHA for packages/cli/src/acp-integration/acpAgent.test.ts:

    09a24781822c298e289c4b2c2eb21b1a51a1fdb8

Remove the review-checkpoint directory before transferring the reviewed repair to the original PR branch.

## Behavior

All six enable surfaces preserve wildcard policies instead of deleting or enumerating them. Exact User and trusted Workspace exclusions can be cleared; scoped REST requests retain their own write boundary and report remaining scopes. System/SystemDefaults, runtime-only and separately retained CLI exclusions survive. In-session callers refuse policy-blocked requests before rediscovery or success. ACP live configurations use their own settings-file sources, and a selected bundled extension keeps its owner when a same-named User server shadows it.

## Evidence obtained before the environment failure

- Independent real-Config reproduction: 2 of 2 cases failed on the original source, demonstrating sibling admission and identical System/User exclusion loss.
- Those 2 cases passed after the initial fix.
- Expanded policy plus watcher run: 57 passed (10 policy, 47 watcher).
- Existing OpenTUI dialog and workspace REST files: 153 passed.
- Added two-scope REST case: 1 passed after accounting for settings migration metadata.
- ACP operator-exclusion case with the attached test patch: 1 passed, 965 skipped.
- Core Config MCP subset: 49 passed, 1,047 skipped.
- Existing Ink dialog/extensions component files: 2 passed.
- Targeted ESLint over the modified source/tests and git whitespace check passed.

These results precede the final cross-workspace and selected-extension-owner adjustments. Independent review reproduced a real cross-workspace policy-injection defect in the first implementation; the final source fixes it using each Config's own LoadedSettings and shared file paths. The final 14-case policy file includes those regressions, but its last run was interrupted before results were available.

## Remaining validation

The dependency build completed, but CLI TypeScript compilation was killed with exit 137. Full build, bundle, typecheck, final formatting/lint, the final focused regression run, and independent post-fix review remain required. No successful final build or CI result is asserted. The original PR's four review threads stay unresolved until this work is verified and delivered there.

The code was reconstructed from the confirmed original head and recorded edits after local execution became unavailable. Review the full diff again before applying it to the original PR.
