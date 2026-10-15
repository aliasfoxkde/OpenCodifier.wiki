# Getting Started

OpenCodifier is a Rust workspace: one `cargo build` produces the `opencodifier` binary (CLI + HTTP server + MCP server), and the default build has **zero ML dependencies** — the deterministic engine and lexical layers are fully functional without any neural model.

**Related pages:** [[Interfaces]] (every subcommand, route, and tool) · [[Decisions]] (the request/response shapes) · [[Engine]] (what runs when you decide) · [[Architecture]] (crate layout and quality gates).

- [Requirements](#requirements)
- [Build](#build)
- [First run: decide](#first-run-decide)
- [The exit-code contract](#the-exit-code-contract)
- [Recipes: ready-to-run graphs](#recipes-ready-to-run-graphs)
- [Validate a graph without running it](#validate-a-graph-without-running-it)
- [Serve over HTTP](#serve-over-http)
- [Development workflow](#development-workflow)

## Requirements

| Requirement | Value |
|---|---|
| Rust | stable channel, **MSRV 1.90** (declared in `Cargo.toml`; `rust-toolchain.toml` pins `stable` locally) |
| Edition | 2024 |
| Runtime language deps | **none** — no interpreter is needed to run the binary; offline training and benchmark tooling never ships in it |
| ML runtime | **not required** — ONNX sits behind the `onnx` feature, llama.cpp behind `llamacpp`; both are optional |
| Network | not required after `cargo fetch` — the product is local and offline by default |

## Build

```bash
git clone https://github.com/aliasfoxkde/OpenCodifier
cd OpenCodifier
cargo build --release
# binary at target/release/opencodifier
```

Or run straight from source (used in the examples below):

```bash
cargo run -p opencodifier-cli -- <subcommand>
```

## First run: decide

The repo commits a native wire fixture carrying a choice + score + boolean in one request:

```bash
cargo run -p opencodifier-cli -- decide --input fixtures/native/request.json
```

What happens:

1. The request is decoded through the native adapter into the canonical IR.
2. The engine walks its fixed stage order (rules, caches, narrowing, scoring, decision, gate — see [[Engine]]).
3. The response prints with a **full distribution per answer**, a multi-dimensional **confidence report**, and a deterministic **execution trace**.
4. Under the fixture's default policy the lexical engine's ~0.5 top confidence lands in the **verify** band, so the CLI exits `2` (policy-gate escalation) after printing everything. **This is not an error** — the runtime refusing to overclaim is the product working.

Two flags change the story:

```bash
# treat a non-decisive outcome as success (exit 0)
cargo run -p opencodifier-cli -- decide --input fixtures/native/request.json --abstain-is-success

# print the execution report (the same JSON projection MCP codify_explain serves)
cargo run -p opencodifier-cli -- decide --input fixtures/native/request.json --trace
```

Other `decide` flags you will actually use:

| Flag | Effect |
|---|---|
| `--format native\|openai\|anthropic\|jev` | which wire format the payload is written in; the response is always canonical native JSON |
| `--policy <FILE>` | a JSON `DecisionPolicy` overriding the request's own policy |
| `--focus-budget <TOK>` | decide long-state questions on a focused BM25 view, escalating to full state when weak (D18) |
| `--ladder <PATH>` | a ladder profile: per-kind gates and per-rung calibration artifacts (D25; see `ladders/` in the repo) |
| `--abstain-is-success` | exit 0 on any non-decisive outcome |

## The exit-code contract

`opencodifier decide --help` documents the table, and scripts can trust it:

| Exit | Meaning |
|---|---|
| `0` | decisive answer accepted — or any non-decisive outcome *with* `--abstain-is-success` |
| `1` | input error (bad payload, decode refusal) — clap's own exit `2` for bad arguments is normalized to `1` so this column stays trustworthy |
| `2` | **policy-gate escalation** — every non-decisive outcome: `abstain`, `escalate`, `verify`, `no_valid_candidate` |
| `3` | internal error |

Exit 2 covers *every* non-decisive outcome because `is_decisive()` is the only honest split the `DecisionOutcome` enum supports. See [[Confidence]] for how outcomes are routed.

## Recipes: ready-to-run graphs

[`recipes/`](https://github.com/aliasfoxkde/OpenCodifier/tree/main/recipes) holds runnable decision graphs with the requests that exercise them and **captured responses** to compare against. `recipes/README.md` documents the capture-and-compare procedure.

The three canonical demonstrations:

| Recipe | What it shows |
|---|---|
| `minimal-choice` | the smallest graph that can decide a choice question (the `filter` node is mandatory — choice questions are decided only over narrowed candidates) |
| `strict-verify` | a deliberately strict 0.95 gate — the refusal *is* the product |
| `boolean-score` | no choice node; lexical evidence below `abstain_below` means abstain, served as HTTP 200 |

Beyond those, the fleet covers the agent-skill areas (model routing, tool gating, tool selection, context pruning, escalation, verification, memory selection, task classification, code-review risk, document relevance, cache eligibility) plus a registry lane. One caution from the README: because a `cache` node makes a *second* identical request report `cache_hit: true`, byte-comparisons use a fresh process.

## Validate a graph without running it

```bash
cargo run -p opencodifier-cli -- graph validate <graph.json>
```

Prints a one-line verdict against the DAG contract (ids, edges, cycles, single output, node-count cap). See [[Engine]] for the graph model and [[Interfaces]] for all `graph` suboperations.

## Serve over HTTP

```bash
cargo run -p opencodifier-cli -- serve
```

- Binds **`127.0.0.1:8177`** by default. Any non-loopback address additionally requires `--allow-remote` (documented as a real risk in the security policy).
- `--graph <FILE>` starts the server on a committed graph instead of the built-in pipeline.
- `--ladder <PATH>` installs a ladder profile for the whole server.

Smoke it:

```bash
curl -s http://127.0.0.1:8177/v1/healthz
curl -s http://127.0.0.1:8177/v1/capabilities
curl -s -X POST http://127.0.0.1:8177/v1/decide \
  -H 'content-type: application/json' \
  -d @fixtures/native/request.json
```

Every route and shape: [[Interfaces]]. Abstention is a `200` with a typed outcome — never an HTTP error.

## Development workflow

```bash
just ci        # fmt + clippy (strict) + tests + doc + cargo-deny + aegis scan
just coverage  # line coverage (cargo llvm-cov)
just bench     # criterion benches for the D9 per-stage budgets
just e2e       # release-binary end-to-end over the real wire (needs `just build-release`)
```

`just ci` is the pre-push contract and mirrors the GitForge pipeline line for line. The full recipe list and the gate list: [[Architecture]]. Contribution rules: [[Contributing]].
