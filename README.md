# Intent Synchronization Protocol (ISP) Layer

ISP tracks which tasks an AI assistant should still carry out when a user changes part of a request. This repository contains research results and an early workflow prototype from Auxtho Labs.

## Research update · 17 December 2026

If you pause one task and ask about another, which files should an AI still save?

**On five small local models, ISP 15 completed 281 of 350 tasks independently (80.3%). A lightweight check with recovery completed 83 (23.7%).** All five models completed more tasks with ISP 15.

We gave each model the same 119 synthetic messages in Korean and English. Seventy messages needed no clarification. Each task involved four existing drafts.

Across all 595 cases, the lightweight check wrote **93 files in error**. ISP 15 wrote **four**. ISP 15 required **no additional model calls** in this test.

Compared with ISP 14, ISP 15 finished 20 more cases independently and asked unnecessary questions in 41 fewer cases. The four remaining wrong writes were the same in both versions.

- [Development note in English and Korean](docs/2026-12-17-when-a-name-is-not-an-assignment.md)
- [Results, methods, limitations and the separate 27B comparison](research/2026-12-17-work-in-progress/README.md)
- [Aggregate counts by model and condition](research/2026-12-17-work-in-progress/results.csv)

[Explore the ISP project history](https://auxtho.com/lineage/isp/)

## Core Flow

```text
request -> controlled run -> visible progress -> review -> closing decision
```

Most AI systems focus on the final output.

ISP Layer focuses on the operating frame around the output:

- what was requested
- what the current goal is
- what scope should be preserved
- where execution is happening
- when the result should return to review
- how the run closes

The goal is simple:

make AI work easier to observe, constrain, and review.

The hard part is not generating outputs.
The hard part is keeping intent consistent from request to decision.

## Prototype Workflow Proof

This repository contains an early prototype workflow proof.

The proof shows two small runs:

1. creating a simple text artifact
2. creating a small landing-page draft with HTML and CSS

The important part is not that files were generated.

The important part is that the work moved through a visible flow instead of disappearing between request and result.

This proof should be read as a workflow proof, not an efficacy benchmark.

## What This Is Not

ISP Layer is not:

- a new foundation model
- a public protocol standard
- a universal agent framework
- a production Auxtho module
- a full protocol disclosure
- a claim that every workflow should operate this way

This repository does not include internal verifier mechanics, fallback chains, lane internals, hidden policy logic, raw provider logs, or security-sensitive implementation detail.

## Relationship to Auxtho

Auxtho remains focused on governed release for AI-assisted internal artifacts.

ISP Layer should be understood as a separate prototype from the design lineage behind Auxtho, not as the current Auxtho production core.

We publish it because the same design concern appears across Auxtho work: AI output should remain bounded, visible, and reviewable before it is treated as complete.

## Observed Reuse Traces

This package may include redacted traces where an assistant used ISP-style framing during real work.

These traces are included as observed reuse examples. They are not presented as novelty claims, benchmark results, or production-readiness evidence.

See [Observed Reuse Traces](docs/observed-reuse-traces.md).

## Generated File Note

The generated `index.html` included in the proof workspace is preserved as the actual output of the run.
Its copy should not be read as the current public positioning for ISP Layer.

## Short Version

AI work should not disappear between request and result.

ISP Layer explores how a request can become a bounded, visible, reviewable run.








