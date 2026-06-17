# Bring-your-own executor

The codemode runtime is designed so the executor is **replaceable**. The default `DynamicWorkerExecutor` runs on Cloudflare Workers; `IframeSandboxExecutor` runs in the browser. Anything that conforms to the `Executor` contract — one method, `execute(code, providersOrFns) => Promise<{ result, error?, logs? }>` — can stand in.

This how-to documents one community-maintained executor that closes three gaps the defaults leave open. It is not part of `@cloudflare/codemode`; the maintainer ships it as a third-party package.

## When the defaults fit

- You deploy on Cloudflare Workers and your tools are JavaScript-only. Stay with `DynamicWorkerExecutor`. It is the simplest path and lives in the same package.
- You run the runtime in a browser tab to sandbox untrusted code there. `IframeSandboxExecutor` is the fit.

## When a third-party executor closes a gap

Three gaps come up often enough to warrant a recipe:

1. **The runtime needs to run off Cloudflare Workers.** A team building on Node, Bun, Vercel, or Lambda still wants the same codemode programming model — one `codemode({ code })` tool, the durable runtime, replay-on-approval — without binding to a specific edge platform.
2. **A subset of the model's code wants to run in Python.** Data-analysis, scientific, or ML-adjacent agents lean on Python libraries that have no JavaScript equivalent.
3. **Tools marked for approval should pause-and-wait at the executor boundary.** The default executor strips approval-gated tools from the providers map; the runtime's pause-and-resume layer handles approvals at a higher level. Some teams prefer the approval signal to be visible inside the executor itself, so a custom kernel can reflect it locally before the runtime takes over.

## A community-maintained executor: `@agentkit-js/aisdk`

The agentkit-js project publishes [`agentkitCodemodeExecutor`](https://www.npmjs.com/package/@agentkit-js/aisdk) — a thin adapter around its kernel matrix. The same kernels back its standalone code execution package; the executor wraps any of them in the codemode `Executor` shape.

| Need                                              | Use kernel                            | Adds                                                 |
| ------------------------------------------------- | ------------------------------------- | ---------------------------------------------------- |
| Run codemode off Cloudflare Workers               | `@agentkit-js/kernel-quickjs`         | Cross-platform JS sandbox (Node, Bun, Vercel, Lambda) — also runs on Workers |
| Python execution                                  | `@agentkit-js/kernel-pyodide`         | CPython-in-WASM, Workers-compatible                  |
| Full process isolation (microVM)                  | `@agentkit-js/kernel-remote`          | E2B / Cloudflare Sandbox tier                        |

### Minimal example

```ts
import { createCodemodeRuntime } from "@cloudflare/codemode";
import { agentkitCodemodeExecutor } from "@agentkit-js/aisdk";
import { QuickJSKernel } from "@agentkit-js/kernel-quickjs";

const runtime = createCodemodeRuntime({
  ctx: this.ctx,
  executor: agentkitCodemodeExecutor({
    kernel: new QuickJSKernel(),
    // Same security policy face the runtime already understands.
    capabilities: {
      allowedHosts: ["api.example.com"],
      cpuMs: 5_000,
      memoryLimitBytes: 64 * 1024 * 1024
    }
  }),
  connectors: [github, repoApi]
});
```

### Python at the edge

```ts
import { PyodideKernel } from "@agentkit-js/kernel-pyodide";

const runtime = createCodemodeRuntime({
  ctx: this.ctx,
  executor: agentkitCodemodeExecutor({
    kernel: new PyodideKernel(),
    capabilities: { allowedHosts: ["api.example.com"], cpuMs: 30_000 }
  }),
  connectors: [...]
});
```

The model writes Python instead of TypeScript inside `codemode({ code })`. Connector calls are surfaced through the same `tools.<connector>.<method>(...)` shape on the kernel side — the executor adapts the Cloudflare codemode wire shape to the kernel's tool-call convention.

## What changes vs the default

- **Replay still works.** The `Executor.execute` contract is single-call, stateless, and the runtime owns the durable log. Swapping the executor does not change replay-on-approval semantics.
- **Determinism still applies.** The [determinism requirement](./runtime.md#determinism-requirement) — the Nth tool call on run 1 must be the Nth tool call on run 2 — is enforced by the runtime, not the executor. Wrapping nondeterministic work in `codemode.step()` is unchanged.
- **Same `codemode.*` sandbox API.** `search`, `describe`, `step`, `run` remain available; the kernel exposes them as the same globals the default executor does.

## What does not change vs the default

- The runtime, connectors, durable log, approvals, rollback — all unchanged. The executor swap is local to one method.
- Connector code does not change. A connector written for the default executor works against the agentkit kernel without modification.

## Where to read more

- Source: [github.com/telleroutlook/agentkit-js — `packages/aisdk/src/codemodeExecutor.ts`](https://github.com/telleroutlook/agentkit-js/blob/main/packages/aisdk/src/codemodeExecutor.ts) — Apache-2.0, structurally typed against the codemode `Executor` interface (no hard dependency on `@cloudflare/codemode`).
- Kernel matrix and isolation tiers: [`packages/core/src/executor/types.ts`](https://github.com/telleroutlook/agentkit-js/blob/main/packages/core/src/executor/types.ts).
- Test coverage for the executor adapter: [`packages/aisdk/src/codemodeExecutor.test.ts`](https://github.com/telleroutlook/agentkit-js/blob/main/packages/aisdk/src/codemodeExecutor.test.ts) — flat-Record + namespaced provider surfaces, positional vs object arguments, console capture, tool-throw surfacing, unknown-tool fail-fast, and `maxIterations` runaway bound.
