# Claude Code Router – Usage & Cost Instrumentation Audit

_Last updated: 2025-11-12_

## 1. Request entry points & routing flow

### 1.1 High-level sequence

```
Claude Code user action (CLI `ccr code` | Web UI | Direct API call)
  │
  ├─ CLI (`src/cli.ts`) spawns local `claude` process with
  │   ANTHROPIC_BASE_URL=http://127.0.0.1:<port>
  │
  ▼
Fastify server bootstrap (`src/index.ts → createServer`)
  │
  ├─ Global `preHandler` hooks (auth, agent injection)
  │
  ├─ Router middleware (`src/utils/router.ts`) rewrites/chooses model
  │   • consults per-project overrides in ~/.claude-code-router/
  │   • enriches `req.sessionId` from `metadata.user_id`
  │   • computes estimated prompt tokens via `calculateTokenCount`
  │
  ▼
@musistudio/llms service (`node_modules/@musistudio/llms/dist/esm/server.mjs`)
  │   • wraps provider adapters & transformer pipeline
  │   • exposes `/v1/messages`, `/v1/messages/count_tokens`, etc.
  │   • streams provider responses (SSE) including `usage` payloads when present
  │
  ▼
Provider API (Anthropic / OpenAI-style / custom)
  │
  ▼
`onSend` hook in `src/index.ts` captures streamed usage → `sessionUsageCache`
```

### 1.2 Entry points

| Channel | Entry file/function | Notes |
| --- | --- | --- |
| CLI | `src/cli.ts` → `executeCodeCommand` (`src/utils/codeCommand.ts`) | Ensures router is running, forwards args to `claude` CLI with overridden env vars fastening to local server. Sets `CLAUDE_CODE_USE_BEDROCK=undefined`, toggles status line integration. |
| Web UI | Vite bundle served from `src/server.ts` → `fastify-static` | UI performs configuration CRUD via `/api/config`, `/api/logs`, etc., and ultimately triggers same `/v1/messages` endpoint for prompts. |
| Direct API | Any HTTP client hitting `POST /v1/messages` | Requests bypass CLI orchestration; authentication enforced via `apiKeyAuth` middleware (`src/index.ts`). |

### 1.3 Claude Code identification

* The anthropic CLI sets `metadata.user_id` to a value containing `_<session UUID>`; `router.ts` extracts this into `req.sessionId` (`src/utils/router.ts`, lines 182-190) for per-session routing and caching.
* Requests originating from `ccr code` inherit environment variables defined in `executeCodeCommand` (lines 12-105) and include Claude-specific transcripts stored under `~/.claude/projects/<project>/<session>.jsonl`.
* No dedicated header distinguishes Claude Code versus other clients; detection relies on the presence of metadata/session artifacts and (optionally) transcripts.

## 2. Model resolution pipeline

Key components:

1. **Token estimation** – `calculateTokenCount` (`src/utils/router.ts`, lines 16-68) uses the `tiktoken` `cl100k_base` encoder to approximate prompt size, including system messages & tool schemas.
2. **Project overrides** – `getProjectSpecificRouter` (lines 80-104) looks for `Router` configs in `~/.claude-code-router/<project>/(config.json|<session>.json)`. This is triggered only when `req.sessionId` is known.
3. **Model selection** – `getUseModel` (lines 106-180) applies heuristics:
   * explicit provider selection via `model="provider,model"`
   * long-context fallback if `tokenCount` or prior usage exceeds `Router.longContextThreshold`
   * subagent override via embedded `<CCR-SUBAGENT-MODEL>` tag
   * force background model for Claude Haiku variants, web-search models, or thinking routes
4. **Agents** – Registered via `src/agents/index.ts`; currently only `imageAgent` is enabled. For qualifying image requests, `imageAgent.reqHandler` injects tool metadata and caches images for secondary calls.

## 3. Metrics & usage collection

### 3.1 What is captured today

| Location | Data captured | Storage | Scope |
| --- | --- | --- | --- |
| `sessionUsageCache` (`src/utils/cache.ts`) | Latest `{input_tokens, output_tokens}` per session ID | In-memory LRU (max 100 entries) | Single session, evicted on overflow or restart |
| `onSend` hook (`src/index.ts`, lines 200-359) | Parses streamed SSE frames. When `event: message_delta` contains `message.usage`, updates `sessionUsageCache`. | None beyond cache | Works for streaming + non-streaming responses. |
| `ccr statusline` (`src/utils/statusline.ts`) | Reads transcript `.jsonl` files emitted by Claude CLI; extracts `message.usage` for display. | Files under `~/.claude/projects/<project>/` | External to router runtime. |
| `/v1/messages/count_tokens` (`src/server.ts`, lines 13-17) | Provides deterministic prompt token estimate for UI / clients. | No persistence | For immediate consumption only. |
| Logging (rotating stream) | Raw request/response metadata if `LOG` enabled in config. | Rotating files under `~/.claude-code-router/logs/` | Optional, not structured. |

**Important:** No cumulative metrics (per-provider call counts, per-model usage) are persisted or exposed.

### 3.2 How streaming usage is handled

```ts
// src/index.ts (excerpt)
if (payload instanceof ReadableStream) {
  const [originalStream, clonedStream] = payload.tee();
  const read = async (stream) => {
    const reader = stream.getReader();
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      const dataStr = new TextDecoder().decode(value);
      if (!dataStr.startsWith("event: message_delta")) continue;
      const message = JSON.parse(dataStr.slice(27));
      sessionUsageCache.put(req.sessionId, message.usage);
    }
  };
  read(clonedStream);
  return done(null, originalStream);
}
```

* Only the most recent `usage` object for a session is retained.
* The cache feeds back into routing (`getUseModel`) to determine long-context eligibility.
* Failure cases (disconnects, missing usage objects from providers) fall through silently; no counters/logs note the absence.

### 3.3 Tool / agent usage

`imageAgent` injects additional prompt context, but tool invocations triggered inside `rewriteStream` (lines 214-327 of `src/index.ts`) do **not** produce separate metrics. Tool outputs are replayed as follow-up `/v1/messages` calls, so any token tracking relies on the provider’s `usage` in the secondary response.

## 4. Cost calculation status

* No cost/pricing tables exist in the repository (`rg "price|cost"` returns matches only in docs/package locks).
* Provider configs (`config.json`) carry API keys, base URLs, model lists, but **no** rate metadata.
* The runtime never multiplies token counts by a price-per-token figure, nor does it aggregate by provider/model.
* The dependency `@musistudio/llms` exposes usage when providers supply it (`include_usage` for Anthropic-compatible APIs) but likewise contains no pricing logic.

> **Conclusion:** The product currently tracks **tokens only**, on a per-session best-effort basis, and computes **no costs**.

## 5. Claude Code–specific behavior

| Area | Implementation | Notes |
| --- | --- | --- |
| CLI orchestration | `executeCodeCommand` (lines 12-105) | Injects environment variables so the official `claude` CLI talks to the router and disables upstream telemetry/cost warnings. It increments a reference count file to keep the daemon running while the CLI session is active. |
| Session handling | Router metadata parsing (`src/utils/router.ts`) | Claude CLI embeds `_session_` in `metadata.user_id`. The router extracts the trailing token to map requests to projects and the session usage cache. |
| Transcript files | Out-of-process (`~/.claude/projects/...`) | Used by `ccr statusline` for token display but not ingested elsewhere. |
| SSE transforms | `rewriteStream` (`src/index.ts`, lines 214-327) | Handles Claude tool streaming protocol, ensuring tool calls triggered by agents (e.g. `analyzeImage`) are executed and stitched back into the stream. Usage from those replayed calls is cached via the same `sessionUsageCache` pipeline. |
| Unique models | None | Claude Code requests rely on the same router configuration (`Router.default`, overrides); no dedicated “claude-code” model map exists. |

## 6. Model selection matrix

| Router entry | Trigger | Model source | Metrics impact |
| --- | --- | --- | --- |
| `Router.default` | Fallback when no other condition matches | Value from config (global or per-project/session override) | Usage stored only per session via cache. |
| `Router.longContext` | Token count > `Router.longContextThreshold` (default 60k) **or** last response’s `input_tokens` > threshold and current prompt > 20k | Config override | No counters; relies on cache to inspect last usage. |
| `Router.background` | Requested model contains both `claude` & `haiku` | Config override | Same as above. |
| `Router.webSearch` | Request has tool with `type` starting `web_search` | Config override | No dedicated tracking of web-search runs. |
| `Router.think` | `req.body.thinking` truthy | Config override | No aggregated metrics. |
| `Router.image` | Triggered by `imageAgent.shouldHandle` | Config override | Secondary `/v1/messages` call initiated; tokens counted per response but no roll-up of tool runs. |
| Custom router | If `config.CUSTOM_ROUTER_PATH` exports a function | Code-defined | Caller responsible for any instrumentation; no hooks provided. |

## 7. Inspecting usage today

| Goal | Steps / commands |
| --- | --- |
| **Estimate prompt tokens before sending** | `curl http://127.0.0.1:3456/v1/messages/count_tokens -H 'content-type: application/json' -d '{"messages": [...], "system": [...], "tools": [...]}'` |
| **Observe streamed token usage** | Run a Claude Code command, then capture SSE frames (e.g. `ccr code "Explain usage" -- --print-events` in Claude CLI). Look for `event: message_delta` frames containing `"usage": {"input_tokens":..., "output_tokens":...}`. |
| **Check last usage cached by router** | Not exposed via API. Requires introspection (e.g. temporary instrumentation or debugger). |
| **View transcripts with usage** | `tail ~/.claude/projects/<project>/<session>.jsonl` – lines with `{ "type": "assistant", "message": { "usage": ... } }` reflect token counts per Claude response. |
| **Inspect server logs** | Enable `"LOG": true` in `~/.claude-code-router/config.json`; files rotate under `~/.claude-code-router/logs/`. Logs contain request/response metadata but no structured summations. |

## 8. Gaps & recommended next steps

| Priority | Recommendation | Effort | Impact | Rationale |
| --- | --- | --- | --- | --- |
| 1 | Introduce a centralized metrics module (e.g., `src/metrics.ts`) that listens to `onSend`/`onError`, records `{timestamp, provider, model, input_tokens, output_tokens, sessionId, agents}` to an append-only store (JSONL/SQLite). | Medium | High | Enables reliable per-model call counts, token aggregation, and future analytics. |
| 2 | Define provider/model pricing metadata (config section or built-in table) and compute cost = tokens × price/1k. Include separate rates for input/output tokens. | Medium | High | Unlocks actual cost tracking, alerts, and reporting. |
| 3 | Expose metrics query surfaces (REST `/api/metrics`, CLI `ccr metrics`, optional UI table). Allow filtering by timeframe, provider, model, session. | Medium | Medium | Makes collected data actionable for operators. |
| 4 | Persist `sessionUsageCache` snapshots periodically (e.g., flush on response end) so long-context heuristics survive restarts and to support rolling averages. | Low | Medium | Prevents cold-start model regressions and retains short-term history. |
| 5 | Instrument agent/tool invocations (image agent & future tools) to log which follow-up calls occurred, including token deltas attributable to each tool. | Medium | Medium | Clarifies cost/usage impact of automated tool chains. |
| 6 | Emit warnings when providers omit `usage` fields, and optionally backfill via `calculateTokenCount` for single-shot responses. | Low | Medium | Improves visibility into under-reported usage. |

## 9. Summary

* **Usage tracking is minimalistic:** only the last `usage` per session is cached; no aggregation or persistence exists.
* **Costs are not computed** anywhere in the runtime stack. Pricing data is entirely absent.
* **Claude Code requests** follow the same routing/middleware as other clients, with the CLI supplying environment overrides and session IDs. Special handling is limited to stream rewriting for tool support.
* **Actionable next steps** focus on introducing a metrics store, describing provider pricing, and surfacing the data via APIs/CLI/UI.

This document should serve as a baseline for implementing comprehensive usage & cost analytics layered on top of the current routing architecture.
