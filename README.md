# Rubik's Cube solver

Kociemba two-phase solver for the make.fun `rubiks-cube-solver-01` bounty.
Node 22+, no dependencies, no installs.

## How it works

- Cubie model with the standard Kociemba coordinates (twist, flip,
  FRtoBR/slice, URFtoDLF, URtoDF, parity). All move tables (7) and pruning
  tables (4) are generated at startup by BFS — the repo ships code only.
- One search is the classic two-phase IDA*: phase 1 reaches the
  `<U,D,R2,F2,L2,B2>` subgroup, phase 2 finishes the cube, both guided by
  the pruning tables.
- Per cube the "axes3" schedule runs: first a guaranteed solution of at
  most 22 moves, then three deep searches — one per U/D axis (whole-cube
  rotations putting U, R, F on top), 24M nodes each — keeping the shortest
  verified solution. A 14-move solution ends the search early (par ≥ 14).
- Every solution is verified by replaying it on the original cube before
  it is written; the ≤22-move fallback always answers every instance.

## Determinism

The search budget is a fixed node count, never the wall clock, and no
randomness or clock reads are used anywhere, so two runs write
byte-identical `solution.txt` files.

## Usage

```
MAKEFUN_INPUT_DIR=<input> MAKEFUN_OUTPUT_DIR=<output> node main.ts
```

Reads `<input>/<id>/cube.txt` for `i001`..`i010` and writes
`<output>/<id>/solution.txt` (moves separated by spaces, half-turn metric).
