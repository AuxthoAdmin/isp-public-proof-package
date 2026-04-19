# Proof of Run

## Intro
This note documents an actual ISP prototype run.

The purpose of the proof is not to claim a full production runtime release.
It shows that ISP can carry a plain request into execution, keep progress visible, and return the result into a reviewable state.

## Proof set

The current proof set shows two consecutive tasks:

1. create `hello.txt` containing exactly `Hello from ISP`
2. create a landing-page draft with `index.html` and `styles.css`

## What this proof demonstrates

- a request entering a visible workflow state
- a run moving through progress instead of disappearing behind a black box
- a result returning into a review-ready surface
- generated files remaining inspectable in a real workspace
- a second run starting as a new task and returning to review again

## What this proof does not claim

- that ISP is a full production runtime release
- that the current Auxtho production core runs directly on ISP
- that all internal verification logic is publicly disclosed

## Why this matters

The important part is not only that files were generated.

The important part is that the work stayed inside a visible operator flow:

request -> execution -> progress -> review -> closing decision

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

## Generated file note

The generated `index.html` is included as the actual output of the proof run.
Its copy is not the current public positioning for ISP.

## Internal agent-assisted development example

A separate internal agent-assisted development example exists, but it is not included in this public proof package because it contains internal workflow detail.

