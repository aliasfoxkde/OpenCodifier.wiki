# Models

OpenCodifier is **useful with zero ML** — the deterministic engine and lexical layers are fully functional without any neural model, and weights never download automatically. Where a deployment does want a model rung, this page is the map: what ships, under what gate, and with what calibration.

**Related pages:** [[Benchmarks]] (how arms are measured; one number per surface) · [[Confidence]] (calibration artifacts) · [[Engine]] (the rung the model rides) · [[Releases]] (why no weights ride GitHub releases).

- [Published weights](#published-weights)
- [The release gate](#the-release-gate)
- [What is open vs withheld](#what-is-open-vs-withheld)
- [Distribution discipline](#distribution-discipline)
- [Calibration artifacts](#calibration-artifacts)
- [Model rungs in the engine](#model-rungs-in-the-engine)
- [Training record](#training-record)

## Published weights

- **[`aliasfox/OpenCodifier-Decision-2B-v6full`](https://huggingface.co/aliasfox/OpenCodifier-Decision-2B-v6full)** — the first gated weights published (with v0.6.1): per-surface numbers, shipped per-kind calibration, and an explicit withheld-corpus disclosure on the model card.
- **[The aliasfox org](https://huggingface.co/aliasfox)** — home of all OpenCodifier model releases.

The model card states plainly what is withheld and why — no "fully open" claims.

## The release gate

**No weights publish until suite ≥ 0.68 AND JevBench ≥ 0.6494** — the arm must beat its base and the community checkpoint on **both** surfaces (`docs/RELEASE_POLICY.md`, binding; enforced in `docs/TRAINING.md`). Quantized variants inherit the gate only with their own replayed numbers, like everything else.

Arms that have cleared both legs (per-surface numbers of record in `docs/TRAINING.md`; do not read these as universal scores — [[Benchmarks]]):

| Arm | Suite holdout (120, locked) | JevBench board (231, public split) | Gate |
|---|---|---|---|
| E1-E (iterb scaffold, 178k rows) | 0.8083 | 0.6840 | PASS ×2 |
| t33p (merged-v6-full, 307k rows) | 0.6917 | 0.6580 | PASS ×2 |

`docs/TRAINING.md` records the standing note that E1-E remained the stronger arm on every leg at fixed recipe, and that the v6full arm agrees far better across lanes (suite→board drop −3.4 vs −12.4). The published artifact of record is the v6full arm; the training doc is the adjudication record.

## What is open vs withheld

| Asset | Disposition | License |
|---|---|---|
| Engine + all code (the repo) | **Open, always** — it is the product and the adoption surface | Apache-2.0 |
| Model weights (own trained arms) | **Open, gate-gated** — publishes only after both release-gate legs pass | Apache-2.0 |
| Training corpus (merged-v5/v6 lineage, teacher-facts, disputes ledger) | **Withheld, private** | not distributed |
| Extraction/consensus machinery (VIVERE lane, multi-family consensus tooling, per-kind calibration fit, slice-probe/parity discipline) | **Process knowledge** — described in docs, artifacts withheld | n/a |

The stated rationale (`docs/RELEASE_POLICY.md`): the corpus is the moat, not the weights; open weights are the advertisement for the engine; and the accepted trade is that Apache-2.0 lets anyone build on them — the price of adoption for a local-first, honest-claims brand. Commercialization paths (training services, a future negotiated corpus release, next-generation gated weights, enterprise support) are preserved by the split.

**License lineage:** every teacher/judge contributing to a corpus that touches a released arm must be permissively licensed (current judges are Apache-2.0). An experimental tier may probe non-permissive teachers, but probe corpora never feed a gated arm and never merge into the corpus of record.

## Distribution discipline

- **Explicit opt-in pull only.** The engine never auto-downloads weights — not at build time, not at runtime (PLANNING.md §73). The base binary stays useful at zero ML.
- **Model integrity (D14):** `models/*.json` manifests record `{file, sha256, bytes, source, license}`; the runtime refuses a mismatch before any tensor is read. Weights are gitignored; manifests are committed; nothing ships in the repo or on GitHub releases ([[Releases]]).
- **Model cards carry:** base-model lineage, gate numbers per surface (one number per surface, never a universal claim), the calibration artifacts shipped (per-kind T), and the license.

## Calibration artifacts

- Calibration is **per question kind** — temperatures keyed by kind in a versioned artifact (`format_version 1`, `scheme "temperature"`, `deny_unknown_fields`, `calibration_version ≥ 1`).
- The shipped artifact version folds into every cache key ([[Engine]]), so adopting a refit invalidates cached decisions.
- Artifacts pass two gates before shipping: the fit must not worsen **ECE**, and must not worsen **AURC** ([[Confidence]]). If the data says no calibration exists for a rung (the embedding rung's degenerate fit), no artifact ships — the engine refuses to fake confidence.
- The published 2B arm ships its per-kind temperature fit (T values recorded per arm in `docs/TRAINING.md`; e.g. T=3.362 for E1-E, T=5.225 for t33p, with per-kind ECE).

## Model rungs in the engine

| Rung | Where | Status |
|---|---|---|
| Relational solver + lexical (zero-ML) | engine default (`EngineHandle::lexical`) | shipped; the floor every model arm must justify itself against |
| Embedding classifier | `opencodifier-model` over any `EmbeddingBackend` | shipped; ordering-only scores, margin-gated |
| Kai-0.6B-ONNX contract + transport | `opencodifier-model::kai` + `opencodifier-runtime::kai` (`onnx` feature) | shipped; fixture-locked parity verified end-to-end on real weights (D33/D34) |
| Julia-1 ONNX contract + transport | `opencodifier-model::julia` + `opencodifier-runtime::julia` (`onnx` feature) | shipped; same parity discipline (D34) |
| llama.cpp decision rung | `opencodifier-model` (`llamacpp` feature) | shipped; prompt-shaped `Classifier` over a loopback llama-server, transport-agnostic core (D26) |
| NLI verbalization verifier | `opencodifier-model::nli` (`nli` feature) | contract + fixture shipped (0.6.1); serving path staged |

Assembly rule that keeps this honest: the rung implements the engine's `Classifier` seam, so any backend that can produce candidate-conditioned distributions is admissible without engine changes — and a swap or refit re-keys every cache mechanically.

## Training record

The full adapter-training research record lives in [`docs/TRAINING.md`](https://github.com/aliasfoxkde/OpenCodifier/blob/main/docs/TRAINING.md): provenance, the costed experiment ladder, the own-model distill program (E1 series), corpus-prep gates, the configuration ledger (measured vs assumed vs falsified), plateau policy, and per-arm verdicts including the falsified ones. Corpus items for the relational/contrastive classes are generated and solver-verified in-engine by `opencodifier-itemgen` (D37) — never emitted unproven.
