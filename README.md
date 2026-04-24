# Intent Synchronization Protocol (ISP) Layer

ISP Layer is an Auxtho Labs concept note and prototype workflow proof for controlled AI execution.

It is not a new model.
It is not a production runtime release.
It is an exploration of how AI work can stay bounded, visible, and reviewable while moving from request to result.

In this public package, controlled execution means keeping a run bounded, visible, and reviewable, not exposing a production orchestration system.

Live lineage page: https://auxtho.com/lineage/isp/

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








