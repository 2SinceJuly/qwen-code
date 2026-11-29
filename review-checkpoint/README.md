# PR #16891 review checkpoint

This branch preserves prepared work for R25-1. It is **not an accepted repair** and does not update the original PR branch.

- Original PR: https://github.com/QwenLM/qwen-code/pull/16891
- Original head: `028b568fc6cabbc0eba6a629a8fdd3cacffaacaf`
- Review: https://github.com/QwenLM/qwen-code/pull/16891#discussion_r4730870465
- Original schema blob: `a7fd384461a33886ced3e657afc610e735880fec`

## Finding and prepared change

The Java request pin uses `@Max(ManagedSessionStoreModels.MAX_SAFE_COUNTER)`, whose value is `9007199254740990`. The OpenAPI request pin still advertises `9007199254740991`. Both the public command and the WebShell submit request reference that pin.

The exact one-line schema correction is stored in `review-checkpoint/mcp-request-pin-bound.patch`. **It has not been applied to the schema file in this checkpoint.** The full Java regression test is already present in this branch. It exercises both request schemas: `9007199254740990` must validate, and `9007199254740991` must be rejected. The existing response regression remains unchanged.

Apply the schema patch from the repository root:

```sh
git apply --check review-checkpoint/mcp-request-pin-bound.patch
git apply review-checkpoint/mcp-request-pin-bound.patch
git hash-object packages/managed-agent-server/contracts/src/main/resources/openapi/managed-agent-public-api.openapi.json
```

The resulting schema blob must be:

`604dc879a3389aad7c5d46d57c5516795aedb58e`

The source hash calculation was checked against the original GitHub blob before calculating that target. The candidate's structured JSON comparison contained exactly one changed pointer:

`/components/schemas/ManagedMcpServerPin/properties/serverRevision/maximum`

All response schemas and the existing contract version remain unchanged. Version `1.126.0` already advances beyond this PR's inspected base version `1.125.0`.

## Evidence and remaining verification

An independent test engineer reproduced the discrepancy at the original head by reading the Java declaration and OpenAPI, then running a BigInt numeric-bound probe in the available JavaScript execution tool. At 990, both declared ranges admit the value; at 991, the schema admits it while the Java declaration excludes it. This is a source-and-numeric reproduction, **not** an execution of Java Bean Validation, the HTTP endpoint, or the repository's JSON-schema validator.

The local execution environment became unavailable. Maven, Checkstyle, `ManagedAgentApiContractTest`, `SurfaceRegistryGateTest`, generated WebShell types, and full CI acceptance remain unverified. The Java test was added but has not been executed.

The GitHub connector successfully saved the 271 KB Java test, but both blob creation and the alternative Contents API timed out while saving the 813 KB schema and replaced their execution runtime. The candidate branch was checked afterward and had not advanced; the expected schema blob was absent. The exact patch preserves the edit without claiming the schema upload succeeded.

Before transferring this work to the original PR: apply the patch, remove the `review-checkpoint/` metadata directory from the production change, review the actual diff, and run the focused checks required by `packages/managed-agent-server/AGENTS.md`. The original review thread remains unresolved pending a validated repair.
