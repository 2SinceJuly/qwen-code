# Cancellation review follow-up checkpoint

Original review: https://github.com/QwenLM/qwen-code/pull/15836
Base: `32d21037845a3dca1a038ab4e70c60975f0444ba`.

## Applied changes

The core changes are applied in this branch: simulated sed cancellation and plan-exit cancellation report interruption; ordinary no-op and timeout results retain their classifications. Pending teammate approval rejection on abort is also handled as cancellation. The scheduler's messages are exported for ACP reuse, the completed-output discard assertion is added, and the marker's aborted-turn coupling is documented and covered.

## ACP changes preserved as an unapplied patch

`acp-cancelled-outcomes.patch` contains the prepared ACP source and test changes. It removes duplicated cancellation messages, restores the shared post-completion stop directive, and asserts the client-visible interruption result as well as the model response. Both ACP files are still unchanged in this checkpoint branch. The execution environment became unavailable, and repeated large-file write attempts did not create the intended blobs.

The patch was applied in memory to the exact base files, checking every hunk and context line. Both resulting Git blob hashes match the hashes captured from the final local working tree before the environment failed:

| File | Expected Git blob SHA after applying the patch |
| --- | --- |
| `packages/cli/src/acp-integration/session/Session.ts` | `9592dc81ef068eb4cdad1278aa3cd1bda3354649` |
| `packages/cli/src/acp-integration/session/Session.test.ts` | `0209dfcce3652efddf3a697494339ff620ceafd5` |

Once an executor is available, apply and verify:

```sh
git apply --check review-checkpoint/acp-cancelled-outcomes.patch
git apply review-checkpoint/acp-cancelled-outcomes.patch
git hash-object packages/cli/src/acp-integration/session/Session.ts
git hash-object packages/cli/src/acp-integration/session/Session.test.ts
```

Remove these checkpoint artifacts after the patch is applied, verified, and committed.

## Actual validation

- Independent reproduction: four missing-marker assertions failed (sed after reading, sed while edit tracking was pending, approved main-session plan exit, and cancelled teammate approval); two completed no-op controls passed.
- Core regression run: all 1,160 tests passed across shell (530), scheduler (597), and plan exit (33). This run preceded the additional pending-approval rejection fix below.
- Self-audit found that the real team manager rejects on abort. An independent added test reproduced this fifth missing-marker path. The catch-path fix and its regression test are included, but their post-fix rerun is still pending.
- The global `qwen` command was unavailable; reproduction used actual tool invocations in the repository tests.
- The full workspace build completed dependencies and was killed with status 137 during CLI TypeScript compilation. It did not complete successfully.
- The ACP test attempt was blocked by the then-unbuilt web-templates dependency. The dependency was later built, but the execution environment became unavailable before the ACP rerun.
- Formatting and `git diff --check` passed before the environment was lost. Final build, bundle, typecheck, ACP tests, mutation probes, and independent post-fix verification are pending.

## Resume validation

Build and bundle the final source, then rerun the relevant files from their package directories:

```sh
npm run build
npm run bundle
npm run typecheck
(cd packages/core && npx vitest run src/core/coreToolScheduler.test.ts src/tools/shell.test.ts src/tools/exitPlanMode.test.ts --coverage.enabled=false --maxWorkers=1)
(cd packages/cli && npx vitest run src/acp-integration/session/Session.test.ts --coverage.enabled=false --maxWorkers=1 -t 'cancel|interrupt|timeout|timed out|abort')
node dist/cli.js --version
```

Confirm that reverting the ACP response-error selection makes the new emitter assertion fail, and removing the scheduler's partial-output guard makes the discarded-output assertion fail. Restore both guards before final validation.

The five original review threads remain unresolved until the follow-up is fully applied, verified, and accepted. This checkpoint is not a claim that the upstream issue is already fixed.

## Submission and review-thread status

No follow-up PR has been created. Opening a draft in QwenLM/qwen-code was rejected with HTTP 403 (`Resource not accessible by integration`). The Browser fallback could not start because the originating connected-browser context was unavailable. Proposed title: `fix: preserve interrupted tool outcomes after cancellation`.

The existing PR description was corrected to document registry-only workflow cancellation with a live caller signal. All five original threads received a factual reply and were reread afterward; all remain unresolved:

- [R1-1: shared ACP notices and unapplied patch](https://github.com/QwenLM/qwen-code/pull/15836#discussion_r4731597361)
- [R1-2: emitter regression prepared; verification pending](https://github.com/QwenLM/qwen-code/pull/15836#discussion_r4731598091)
- [R1-3: scheduler discard assertion committed](https://github.com/QwenLM/qwen-code/pull/15836#discussion_r4731598835)
- [R1-4: producer fixes, independent reproduction, validation limits](https://github.com/QwenLM/qwen-code/pull/15836#discussion_r4731596608)
- [R1-5: documented signal coupling and corrected PR description](https://github.com/QwenLM/qwen-code/pull/15836#discussion_r4731599664)
