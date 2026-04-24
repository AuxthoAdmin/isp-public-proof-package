# Prototype Workflow Proof

## Intro
This note documents an early prototype workflow run for ISP Layer.

The purpose of this proof is not to show AI capability or model performance.

The purpose is to show an operating flow:

```text
request -> execution -> visible progress -> review -> closing decision
```

## Proof set

The current proof set shows two consecutive tasks:

1. create `hello.txt` containing exactly `Hello from ISP`
2. create a landing-page draft with `index.html` and `styles.css`

The tasks are intentionally small. The purpose is not to demonstrate task difficulty, but to show the run shape: request, progress, review, and closure.

## What this proof demonstrates

- a request entering a visible workflow state
- a run moving through progress instead of disappearing behind a black box
- a result returning into a review-ready surface
- generated files remaining inspectable in a real workspace
- a second run starting as a new task and returning to review again

## What this proof does not claim

- that ISP Layer is a full production runtime release
- that the current Auxtho production core runs directly on ISP
- that all internal verification logic is publicly disclosed
- that this is an efficacy benchmark

## Why this matters

The important part is not only that files were generated.

The important part is that the work stayed inside a visible operator flow:

request -> execution -> progress -> review -> closing decision

This proof should be read as a workflow proof, not an efficacy benchmark.

The hard part is not generating outputs.
The hard part is keeping intent consistent from request to decision.

## Supporting assets

Screens:
- 00-idle.png
- 01-first-running.png
- 02-first-review-ready.png
- 03-second-running.png
- 04-second-review-ready.png

Generated files:
- hello.txt
- index.html
- styles.css

## Observed reuse traces

This proof set can also include redacted traces where an assistant used ISP-style framing during real work.

These traces are included as observed reuse examples only. They are not presented as novelty claims, benchmark results, or production-readiness evidence.

See `docs/observed-reuse-traces.md`.

## Generated file note

The generated `index.html` is included as the actual output of the proof run.
Its copy is not the current public positioning for ISP Layer.
