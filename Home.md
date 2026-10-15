# OpenCodifier

**A local-first, deterministic-first AI decision runtime.** OpenCodifier turns unstructured state into small, machine-actionable typed decisions — `Choice`, `Boolean`, `Score` — using the cheapest reliable mechanism at each stage, so expensive generative AI only runs when necessary.

It is **not** a chatbot, not an LLM wrapper, not a decision-tree classifier, and not a "Jev clone" (Jev/System One compatibility is one adapter mode, not the identity). It is the decision *substrate* an AI system calls **before** invoking a large model.

**Status:** `v0.6.1` live (published 2026-10-15) — pre-1.0, but real and runnable today. The canonical IR, four schema adapters, the deterministic engine, the CLI / HTTP / MCP / WASM / FFI interfaces, and the first gated model weights are all shipped and tested.

---

## The idea in four commitments

| Commitment | What it means |
|---|---|
| **Deterministic first** | Exact rule → cached decision → metadata filter → lexical match → embedding → small classifier → decision model → verifier → escalate. Never run a more expensive layer than the question requires. |
| **Typed probabilistic decisions** | Every answer carries a full distribution and *calibrated* confidence — raw softmax is never exposed as confidence. |
| **Abstention is success** | Low confidence yields an explicit abstain or escalate, never a forced guess. |
| **Local, offline, private** | No telemetry, no cloud calls, no accounts, no API keys. The server binds `127.0.0.1` unless told otherwise. |

The base binary is **useful with zero ML**: the deterministic engine and lexical layers are fully functional without any neural model.

## Try it in one command

```bash
cargo run -p opencodifier-cli -- decide --input fixtures/native/request.json
```

The committed native fixture carries a choice + score + boolean in one request. The response has a full distribution per answer, a multi-dimensional confidence report, and the deterministic execution trace. Under the fixture's default policy the lexical engine's ~0.5 top confidence lands in the **verify** band, so the CLI prints the complete response and exits `2` (policy-gate escalation) — the runtime refusing to overclaim *is* the product working. Add `--abstain-is-success` to exit `0`, or `--trace` to print the execution report.

Full walkthrough: **[[Getting-Started]]**.

## Wiki contents

### Learn

| Page | What it covers |
|---|---|
| [[Decisions]] | The canonical IR: choice / boolean / score, distributions, error codes, `trace_version` |
| [[Confidence]] | Multi-dimensional confidence, outcome routing, the calibration mandate |
| [[Engine]] | Pipeline stages, the escalation ladder, caches and cache keys, the relational solver, `LadderPolicy`, graphs as DAGs |
| [[Architecture]] | The 11 crates, dependency-direction rules, the feature matrix, workspace lints and quality gates |
| [[Benchmarks]] | The four eval surfaces, one number per surface, `board.csv`, the cost methodology |

### Build

| Page | What it covers |
|---|---|
| [[Getting-Started]] | Build requirements, `just` recipes, first run, the exit-code contract, recipes/, HTTP quickstart |
| [[Interfaces]] | CLI subcommands, every HTTP route, the six MCP tools, WASM, the C-ABI FFI |
| [[Models]] | HuggingFace releases, the release gate policy, calibration artifacts, training pointers |
| [[Releases]] | v0.6.1, the 9-target asset matrix, attestations, release history back to v0.1.0 |
| [[Playground]] | The games program, the Decisions SDK, the honesty rules, the site pages |

### Participate

| Page | What it covers |
|---|---|
| [[Security]] | Security policy, the aegis scanning gate, input-hostility invariants, loopback default |
| [[Contributing]] | Working agreement, commit conventions, the lifecycle, GitForge as CI platform of record |
| [[FAQ]] | Why not a chatbot, why abstention, why no Python, why ONNX behind a trait, license, telemetry |
| [[Roadmap]] | Live phase status from `docs/PLAN.md` and what is next |

## Where the truth lives

- Founding spec (source of truth for intent): `docs/PLANNING.md` (§§1–80)
- Live execution plan: `docs/PLAN.md`
- Binding decision records: `docs/DECISIONS.md` (they supersede anything contradictory)
- Architecture: `docs/ARCHITECTURE.md`
- Comparison page of record for every measured claim: `docs/BENCHMARKS.md`

## Links

- Repo: <https://github.com/aliasfoxkde/OpenCodifier>
- Live site + measured benchmark board: <https://opencodifier.pages.dev>
- Weights: <https://huggingface.co/aliasfox/OpenCodifier-Decision-2B-v6full> (org: <https://huggingface.co/aliasfox>)
- Releases: <https://github.com/aliasfoxkde/OpenCodifier/releases> (current: v0.6.1)
- License: Apache-2.0
