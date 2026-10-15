# FAQ

Short answers with pointers to the record. Deep dives: [[Decisions]] · [[Confidence]] · [[Engine]] · [[Architecture]] · [[Benchmarks]] · [[Models]].

- [What OpenCodifier is](#what-opencodifier-is)
- [Design choices](#design-choices)
- [Practical questions](#practical-questions)

## What OpenCodifier is

**Is it a chatbot?** No — and not an LLM wrapper, not an agent framework, not a vector database, not merely a classifier, and not merely a decision tree (PLANNING.md §2). It is a **decision runtime**: unstructured state in, small machine-actionable typed decisions out, with calibrated confidence and a deterministic execution trace. It never generates prose answers; a free-form generation field in a schema is refused as `unsupported_generation_field`, never pretended.

**Is it a "Jev clone"?** No. Jev/System One compatibility is **one adapter mode** (`--format jev` / `x-opencodifier-format: jev`), not the identity (D31). There is deliberately no `/v1/systemone` route: headers compose, brands should not.

**Is it a decision-tree classifier?** No — that phrase undersells the architecture. It is deterministic rules + hierarchical decision graphs + lightweight semantic models + candidate narrowing + verification + caching + calibrated confidence composed into one pipeline.

## Design choices

**Why does abstention exist? Why is "I don't know" a success?** Because a forced guess ships a wrong answer with high confidence. Low confidence yields an explicit `Abstain` or `Escalate` outcome — a `200` over HTTP, a typed outcome over MCP, exit `2` on the CLI. Abstention is a feature, never an error, and the calibration/selective-prediction machinery exists to make the abstain boundary *measured* rather than guessed ([[Confidence]]).

**Why not Python at runtime?** Determinism, latency, and distribution. The runtime is a single Rust binary with no interpreter, no pip, no model-server process. Python exists only in offline training/benchmark tooling, which never ships in the binary (PLANNING.md §73 Rule 4).

**Why is ONNX behind a trait?** So the model can be replaced without changing the decision API, and so the core never depends on an ML runtime at all. `InferenceBackend`/`EmbeddingBackend` are sync, object-safe, logits-only traits ([[Architecture]]); `ort` sits behind one feature in one crate (D2/D11). Any backend that can produce candidate-conditioned distributions is admissible — including the llama.cpp rung (D26), which implements the engine's `Classifier` seam instead of pretending to be a tensor backend.

**Why hand-written BM25 instead of a search engine?** Measured rejection (D4): fastembed hard-pins an incompatible ONNX runtime version and drags model downloads into a privacy-first local crate; tantivy is a full search engine (index files, concurrency, a git dependency) for what is an in-memory top-k over ≤256 candidates. ~200 lines of BM25, property-tested against hand-computed IDF/tf values, with embeddings supplied by a trait — nothing downloads at runtime, ever.

**Why is raw softmax probability not confidence?** Measured, not assumed: raw winner probability was uncalibrated at every measured model (ECE 0.048–0.626), and a better-calibrated model can rank worse for selective prediction. Calibration is mandatory before any confidence is exposed, and artifacts must not worsen ECE or AURC ([[Confidence]]).

**Why f64 in Rust for all decision math?** So CPU/GPU/quantization cannot change a decision (D7). ONNX graphs return logits; Rust converts. Cross-implementation float equality is never assumed (~5 ULP measured, never bit-identical — D2).

**Why is the fastest tier not a model?** Because the zero-ML floor undercuts it where it matters: the relational solver + lexical stack decides metadata and relational-structured questions at millisecond latency with zero download, and models are only bought when cheaper layers abstain (D16 amendment). The ladder is the point.

**Why "one number per surface"?** Because cross-surface divergence is large and structural — every system wins on a suite it chose ([[Benchmarks]]). A single universal accuracy figure would be the least honest number in the project.

## Practical questions

**What license?** Apache-2.0, for the engine and for released weights. The training corpus and extraction machinery are withheld ([[Models]]).

**Does it phone home?** No telemetry, no analytics, no cloud calls, no accounts, no API keys. The only network connections are the loopback server you start and an explicit model install you request ([[Security]]).

**Does it download models automatically?** Never — not at build time, not at runtime. Weights are explicit opt-in pulls, SHA-256-verified against a manifest before use.

**Does it need a GPU?** No. The engine and lexical layers are pure CPU; the measured model arms are CPU llama.cpp rungs. Vulkan/device legs were measured and recorded, but nothing requires them.

**Does it work offline?** Yes — that is the default posture, and the website holds to the same bar (zero external requests).

**What runs with zero ML installed?** Everything deterministic: rules, caches, metadata + BM25 narrowing, the relational solver, calibration seams, graphs, all five transports, and the traces. The WASM playground artifact is exactly this stack.

**Where do the numbers come from?** Every benchmark figure traces to a committed run recorded in `docs/BENCHMARKS.md` and `board.csv`; the live board page renders that CSV and never hand-types a figure ([[Benchmarks]]).

**Is the API stable?** Not yet — the project is pre-1.0 (`0.x`), version 0.6.1 at writing. Breaking changes are recorded in the changelog; the frozen v1 contracts (IR shapes, trace version, cache-key discipline, error-code stability) are listed in [[Decisions]] and [[Architecture]].

**What happened to v0.6.0?** The tag name is unavailable on the GitHub release index (tombstoned server-side); the 0.6 line ships as **v0.6.1** ([[Releases]]).
