# Interfaces

One engine, five transports. Every interface drives the same `EngineHandle` facade and the same pipeline — no interface reimplements pipeline logic — and the same stable error envelope (`{"error": {"code", "message"}}`) everywhere.

**Related pages:** [[Getting-Started]] (install + first run) · [[Decisions]] (payload shapes) · [[Engine]] (graph documents) · [[Security]] (why every transport defaults local).

- [Rust library](#rust-library)
- [CLI](#cli)
- [HTTP API](#http-api)
- [MCP](#mcp)
- [WASM](#wasm)
- [FFI (C-ABI)](#ffi-c-abi)
- [Agent skills](#agent-skills)

## Rust library

`opencodifier_engine::EngineHandle` is the one facade: `EngineHandle::lexical()` (the zero-ML constructor — relational solver over BM25), `decide` / `decide_with_report`, `validate_graph`, `health`, `with_ladder` / `with_rungs`, `ephemeral(graph)` for content-addressed ad-hoc runs. Sync, embeddable in any host (D5).

## CLI

Binary: `opencodifier` (crate `opencodifier-cli`, clap v4). Subcommands:

| Subcommand | Purpose |
|---|---|
| `decide` | decide one request; `--input <path>` (or `-` for stdin), `--format native\|openai\|anthropic\|jev`, `--policy <path>`, `--trace`, `--focus-budget <tokens>`, `--ladder <path>`, `--abstain-is-success`, and (feature-gated) the llama.cpp rung flags |
| `graph validate` | validate a graph document against the DAG contract; one-line verdict |
| `serve` | HTTP server on `127.0.0.1:8177` by default; `--bind`, `--allow-remote`, `--graph`, `--ladder` |
| `mcp serve` | MCP server over stdio; same engine as HTTP |
| `models verify` | D14 digest gate — verify model artifacts against their SHA-256 manifests |
| `ladder fit-boolean` | offline fitter: sweep boolean thresholds, emit a ladder profile document (D25) |
| `recipe list` / `recipe install` | enumerate and install the built-in recipe fleet |

Exit codes (D13 — documented in `--help`, trustworthy from scripts): `0` accept (or non-decisive with `--abstain-is-success`) · `1` input error (clap's own bad-arg exit 2 normalized here) · `2` policy-gate escalation — **every** non-decisive outcome · `3` internal error. Accessibility contract: `--help` is plain text, zero ANSI escapes when piped, and every subcommand's `--help` exits 0.

## HTTP API

Server: `opencodifier serve` (axum 0.8, D12 amended). Default bind **`127.0.0.1:8177`**; any non-loopback bind additionally requires `--allow-remote`. Body cap 1 MiB at the socket; the sync engine runs via `spawn_blocking`, never on the async workers.

| Method | Path | Shape |
|---|---|---|
| `POST` | `/v1/decide` | canonical decision request → native decision envelope (answers + confidence + outcome + trace + metrics). **Abstention is `200`**, never an error |
| `POST` | `/v1/batch` | up to **16** canonical requests; per-item `{"response"}` or `{"error"}` results — one item's refusal is that item's envelope, never a failed batch (`schema.limit_exceeded: max_batch` above 16) |
| `POST` | `/v1/chat/completions` | OpenAI-shaped shim: `messages` flatten to state text, a strict `response_format` JSON schema becomes the decision questions; the answer returns in the chat envelope |
| `POST` | `/v1/graph/validate` | graph document → structural verdict (`graph.*` codes) |
| `POST` | `/v1/graph/run` | `{"graph": <GraphDocument>, "request": <canonical request>}` → standard envelope + an `"identity"` object naming the identity actually executed under (D19: content-addressed, ephemeral engine, never the serving cache) |
| `POST` | `/v1/validate` | request preflight — decodes through the selected adapter, keeps the runtime's own verdict shape |
| `GET` | `/v1/models` | the model identity/manifest the engine currently serves |
| `GET` | `/v1/capabilities` | implemented surface (limits, `max_batch`, engine identity) |
| `GET` | `/v1/healthz` | liveness |

Error contract: `{"error": {"code", "message"}}` on every route; HTTP status by class (4xx input, 5xx engine faults); codes are the owning crate's stable strings (`schema.*`, `engine.*`, `graph.*`).

**Wire-format selection (D30):** the `x-opencodifier-format` request header — `native` (default) | `openai` | `anthropic` | `jev`, valued with the adapters' own stable names, case-insensitive; an unknown name is `400 schema.invalid_value` naming the supported set, never a guess. Decode and encode are symmetric per request (an OpenAI-shaped client gets an OpenAI-shaped answer), the graph routes stay native-only, and errors keep the one native envelope on every route. Cache identity is unchanged by construction: decisions are keyed on the canonical IR *after* decode, so the same semantic request as `native` and as `openai` shares one entry.

**There is no `/v1/systemone` route and none is claimed** (D31): the format header already carries the whole Jev capability, and promoting a Jev convention to a top-level route would advertise an adapter mode as the product's shape. Revisit condition: a named consumer that cannot set a header.

## MCP

`opencodifier mcp serve` — rmcp **2.2** (D1 pin; the 3.x major line is not adopted, D17) over **stdio only**, so the surface is local by construction: there is no socket to bind and no flag that opens it outward.

Six tools: `codify_decide`, `codify_batch`, `codify_graph`, `codify_validate`, `codify_verify`, `codify_explain`.

- Same engine as HTTP (`EngineHandle`), same error envelope and stable codes; the crate's only own code is `mcp.batch_too_large`.
- `codify_batch` accepts at most **16** requests and decides items independently.
- Abstention is a **successful** tool result carrying the typed outcome.
- `codify_graph` exposes the active graph document (identity, node count, parallelism, cache state, validated DAG) — local introspection of a local runtime.
- `codify_explain` serves the engine's execution-report JSON projection — the same one `decide --trace` prints (one definition, D6 fold).
- Tool failures are tool-level results (`is_error: true`), never protocol errors.

Point any MCP host at the binary and the runtime's decisions become host-side tool calls.

## WASM

`crates/opencodifier-wasm` (D23) compiles the **zero-ML stack** (core + engine + schema) to `wasm32-unknown-unknown`. `WasmEngine` answers native-schema JSON with typed error codes:

| Method | Mirrors |
|---|---|
| `decide(request_json)` | `/v1/decide` |
| `decide_batch(requests_json)` | `/v1/batch` |
| `validate_graph(graph_json)` | `/v1/graph/validate` |
| `run_graph(graph_json, request_json)` | `/v1/graph/run` |
| `identity()` | the engine identity the answers are cached under |
| `opencodifier_version()` | engine semver |

- The model rung stays native — stated, not hidden (D23): no browser model path ships until its own integrity + supply-chain record exists.
- **Conformance fixtures** pin the wire shapes; the artifact is proven in Node over the same module the browser loads (`just check-wasm`: host tests, wasm32 compile, `wasm-pack --target nodejs` build, Node smoke).
- The engine identity (including semver) is what cache keys fold — visible to the embedder via `identity()`.
- Platform seams are declared, not discovered (D23): the clock reads the host's monotonic time via a target-gated `web-time` re-export, and parallel waves are compile-time gated off on wasm32 (`parallel_waves = 0` by construction). Native behavior byte-identical.
- Security posture is structural: no dynamic native code, no filesystem, no network, no storage API, no telemetry channel; every entry point decodes through validating adapters.
- Releases ship a **dual-glue bundle** (`pkg-web/` + `pkg-nodejs/`); the site's playground runs this exact artifact in the visitor's tab — see [[Playground]].

## FFI (C-ABI)

`crates/opencodifier-ffi` (D24) — the zero-ML runtime as a C-ABI **static library** over the same `opencodifier_engine::wire` module the WASM binding calls: one wire contract, every transport.

- Entry points (ten): `oc_version`, `oc_engine_lexical_new`, `oc_engine_destroy`, `oc_decide`, `oc_decide_batch`, `oc_validate_graph`, `oc_run_graph`, `oc_identity`, `oc_last_error`, `oc_string_free`.
- Contract: NULL return + `oc_last_error()` on refusal; the last error is **thread-local** and valid only until the next `oc_*` call on that thread (copy it first); strings are caller-freed with `oc_string_free`, except `oc_last_error`/`oc_version` results, which are not caller-owned.
- Panic and null-argument guards on the boundary; stable `ffi.*` codes alongside `schema.*` / `engine.*` / `graph.*`.
- `include/ocffi.h` is hand-written and its signatures are **re-declared in the integration tests**, so header and implementation cannot drift silently.
- `oc_engine` is `Send + Sync`. The iOS matrix leg ships this staticlib (an `ar` archive of arm64 objects — honestly producible without an Apple SDK).

## Agent skills

[`skills/`](https://github.com/aliasfoxkde/OpenCodifier/tree/main/skills) carries agent-facing usage skills across the eight §33 areas — routing, model-selection, tool-selection, tool-gating, context-pruning, escalation, verification, memory-selection — each grounded in the shipped `/v1/decide` shape, plus the shared calling protocol. [`recipes/`](https://github.com/aliasfoxkde/OpenCodifier/tree/main/recipes) is the runnable counterpart ([[Getting-Started]]).
