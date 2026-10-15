# Benchmarks

OpenCodifier's evaluation discipline has one headline rule: **one number per surface, never a universal claim.** Cross-surface divergence is itself a finding — the same system scores wildly differently on suites it did not choose — so every number this project publishes is labeled with its surface and traceable to a committed run.

**Related pages:** [[Models]] (the release gate's two surface legs) · [[Playground]] (the board page on the live site) · [[Engine]] (the rungs being measured).

- [The four surfaces](#the-four-surfaces)
- [Our two working boards](#our-two-working-boards)
- [The data of record](#the-data-of-record)
- [Cost methodology](#cost-methodology)
- [Composite scores](#composite-scores)
- [Methodology and integrity rules](#methodology-and-integrity-rules)

## The four surfaces

The evaluation landscape is four surfaces, not one (`docs/RESEARCH.md` §14.1):

| Surface | Scale | Who runs it | What it is good for |
|---|---|---|---|
| **JevBench public split** | 231 items (choice 139 / noul 74 / score 18) | upstream authors' harness, run by us | the one benchmark with published external rows *and* runnable by us — the shared axis |
| **Benchmark Heaven "Jev models" board** | 1,500 self-hosted / 600 hosted decisions; 92 systems | third party, author-submitted | the ranked board; official composite is a harmonic mean over Intelligence / Calibration / Speed / Cost |
| **jabr classifier benchmark** | 49 tasks / 869 cases | third party | an independent OOD gate |
| **jevbench.xyz** | first-party run archive | JevBench itself | reference rows with full published artifacts |

Documented examples of why mixing is forbidden (§14.1): one external system scores 0.766 on its own README suite, 0.583 on jabr, and 55.8–58.4 on the 231; another posts 73.71 family-macro on the 231 and 19.5 on Heaven. Every system wins on a suite it chose — so no number is portable across surfaces, and this wiki deliberately does **not** restate per-arm figures. Read them where they live: [`docs/BENCHMARKS.md`](https://github.com/aliasfoxkde/OpenCodifier/blob/main/docs/BENCHMARKS.md) and `board.csv`.

## Our two working boards

Beyond the public surfaces, the project maintains two internal measurement instruments:

- **Board A — JevBench public split**, run through the **authors' own harness package** (their runner, their scoring — zero drift by construction). Method of record: `benchmarks/decision-model/JEVBENCH.md`: serial, no-retry, **zero synthesized probabilities**, full replay determinism. This is also the second leg of the [[Models|model release gate]].
- **Board B — the locked 120-item suite** (`benchmarks/decision-model/`, byte-locked, seed-fixed, ground truth by construction; classes: metadata_match / lexical_semantic / relational_compositional, 40 each). Used to **tier** models for the runtime (the D16 tier scheme: frontier / reference / balanced / fast, re-measured continuously). Internal context — **not comparable** to Board A, and never quoted as one.

The zero-ML engine is a measured arm on both boards, which is what makes the ladder's floor claim checkable rather than rhetorical.

## The data of record

| Artifact | Role |
|---|---|
| `docs/BENCHMARKS.md` | **the comparison page of record** — both working boards, the full run board, external rows with provenance, cost tables, methodology |
| `benchmarks/decision-model/results/board.csv` | **machine-readable copy of every table** in that page, regenerated from it (`runner/board_csv.py`) so the CSV never drifts |
| `site/board.csv` | synced copy the live board page renders client-side (`just site-board` before deploy) |
| `benchmarks/decision-model/results/REPORT.md` | the model-pick narrative record: methodology, quant ladders, findings, threats to validity, reproduction commands |
| `benchmarks/decision-model/results/models.manifest.json` | SHA-256 pin of every measured model artifact (D14 discipline extended to evaluation) |

The live, filterable board: [opencodifier.pages.dev/benchmarks.html](https://opencodifier.pages.dev/benchmarks.html) — parsed in the browser from `board.csv` (quote-aware RFC 4180, no dependencies); filters and derived metrics are computed client-side with disclosed formulas; ranking is **per benchmark surface**, never across them. The page never hand-types a number: if a figure is not in the CSV or the docs of record, it does not ship.

## Cost methodology

"Cost" for self-hosted inference is amortized hardware, not invoices. The project adopts the third-party board's own methodology (benchmarkheaven.com/jev-models, accessed 2026-10-07): every self-hosted system is priced on the hardware that runs it,

```
cost_per_1k = (hardware $/hour) × (p50 latency in seconds) / 3.6
```

with **$0.0125/hour** as the CPU pricing basis (derived from that board's cheapest published row). Two cost rows are published side by side, because they answer different questions:

- **modeled CPU cost** — what owned hardware amortizes to per 1,000 decisions, at measured p50;
- **billed-equivalent** — the same workload priced at a representative hosted API rate (`(in × $0.10 + out × $0.40) / 10⁶` per decision), a parameter, not a vendor quote.

Every cost row names its **task** (which board its p50 comes from) and its measured **tokens per decision**. The earlier "$0 marginal cost" phrasing was retired on 2026-10-07 in favor of these modeled figures — marginal cost on owned hardware is electricity and amortization, not zero. Full tables with all caveats: `docs/BENCHMARKS.md` (§ Cost per 1,000 decisions).

## Composite scores

- **OpenCodifier's composite** (which arm should a deployment pick): `Overall = 100 × (0.45·A_trust + 0.30·Spd + 0.25·Res)` where `A_trust = clamp(accuracy − ECE)`, speed and size are log-scaled clamps — every component measured, weights a stated choice, not a discovery. Scored rows are arms resident and measured on the reference host.
- **The third-party board's composite** is a **harmonic mean** over Intelligence / Calibration / Speed / Cost (25:25:25:25, adjustable) — harmonic means punish the weakest axis hardest, which is why an unmeasured intelligence number on *their* suite is the binding unknown for any submission.
- **Board-submission posture** (`docs/board-submission-prep.md`): only a run Benchmark Heaven executes itself is official; our own numbers are context, and no zero-cost claim is made anywhere.

## Methodology and integrity rules

1. **One number per surface, always labeled.** No universal "accuracy" figure exists anywhere in the project.
2. **No unnumbered claims.** If a sentence states a figure, it exists in the docs of record; it is linked or footnoted.
3. **Byte-locked, seed-fixed suites**; ground truth by construction where possible; determinism replay before any number is of record.
4. **Provenance per row**: whose harness, whose run, what quantization, what host; external rows keep their own published numbers with citations — never re-measured silently.
5. **Weights are pinned by SHA-256 manifest** in evaluation, exactly as at serving time.
6. **Abstention-aware metrics count**: calibration and selective-prediction columns (ECE, auto@k coverage) sit beside accuracy, because a runtime that can abstain is measured on what it does *not* answer too.
