# Rubik's Cube Solver

[![make.fun bounty](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![Rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/xclouds8/rubiks-cube-solver-01/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![Reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/xclouds8/rubiks-cube-solver-01/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

An own two-phase Rubik's Cube solver for the [make.fun rubiks-cube-solver-01-run-20261129 bounty](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129). No dependencies, Node 22, deterministic.

## What it does

`main.ts` reads each scrambled cube (`/input/<id>/cube.txt`, a 54-letter facelet string) and writes a solution (`/output/<id>/solution.txt`, space-separated moves in the half-turn metric). It solves all 10 cubes within the 60-second limit, deterministically — two runs produce byte-identical output.

## How it works

A two-phase solver written from scratch (own cubie model and move tables, verified move-for-move against the kit's cube model):

- **Phase 1** — reach the subgroup where corners and edges are oriented and the middle slice is solved, using twist (2187) + flip (2048) + slice (495) coordinates with combined pruning tables (slice×twist, slice×flip) plus a (twist, flip) pattern database.
- **Phase 2** — finish inside the subgroup with full corner permutation (40320) + full U/D-edge permutation (40320) + slice permutation (24), with combined pruning tables.
- **Search** — IDA* over phase-1 depth with iterative deepening on total length, run in 12 orientations (6 cube rotations × inverse) with a fixed node budget per variant; the shortest solution wins. Node-count budgets only — no clock, no randomness, fully deterministic.

## Results (practice set, official scorer)

| | Score | Avg moves | Runtime |
|---|---|---|---|
| Kit two-phase baseline | 564,967 | 21.7 | ~3 s |
| **This solver** | **745,064** | **18.0** | **~40 s** |

All 10 practice instances solved; grade-local `passed: 1`. The solver was also dueled against cheaper variants (1M nodes/variant: 715,552) on two self-generated random sets from the kit generator to confirm it is not overfit to the practice set.

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
