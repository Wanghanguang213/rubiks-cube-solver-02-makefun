# Rubik's Cube Solver

Entry for the make.fun bounty [“Build the best Rubik's Cube solver, 6 December 2026”](https://make.fun/bounty/rubiks-cube-solver-01-run-20261206).

`main.ts` is a self-contained Node program (standard library only, no build
step, no dependencies). It answers every instance of a set: for each instance
`<id>` it reads `/input/<id>/cube.txt` — a 54-letter facelet string in
Kociemba's order (faces U, R, F, D, L, B) — and writes its answer as
`/output/<id>/solution.txt`, a space-separated move string in the half-turn
metric (e.g. `D F2 L F' L' D' B2`), creating the output directory itself.

## Method

- Cubie-level cube model with Kociemba's move tables and coordinates
  (twist, flip, slice, permutations). All pruning/move tables are computed at
  run time from first principles; no data files are shipped.
- Kociemba two-phase search (phase 1 into the `<U,D,R2,F2,L2,B2>` subgroup,
  phase 2 to solved), strengthened three ways:
  - a large deterministic **node budget** per direction (1,000,000 nodes),
    enumerating phase-1 candidates and keeping the shortest total solution
    instead of stopping at the first one found;
  - the cube and its **inverse** are both solved and the shorter solution wins;
  - adjacent same-face turns are merged before output.
- **Anytime structure with a guaranteed fallback.** Pass 1 solves every
  instance with the proven 1,000,000-node budget above, so a complete answer
  set always exists. Pass 2 then *deepens* only the longest solutions (where
  the score headroom lives) with a 2,000,000-node budget per direction,
  longest-first, paid from one shared extra-node pool (16,000,000 nodes) for
  the whole set; each instance keeps the best solution found. The pool caps
  total work at roughly 1.8x the pass-1 work.
- Deterministic: every budget — including the pass-2 pool — is a node count,
  never wall-clock time, so two runs on the same input produce byte-identical
  output.

## Local verification (official kit grade-local)

- New run practice set (drand round 34540713): **683,493**, house baseline
  two-phase 1.0.0 scores 585,405 on the same set (+17%); 10/10 solved,
  slowest execution 12.6 s of the 60 s wall budget (21%), byte-identical on
  regrade. (Pass 1 alone scores 662,272 in 8.2 s; pass 2 adds the rest.)
- Previous run practice set: **629,933** vs baseline 564,967 (+12%),
  slowest execution 11.2 s (19%) — no regression against the pass-1-only
  version's 627,177 on the same set.
- A flat 2,000,000-node variant reaches the same 683,493 on the new set but
  needs 26–29% of the wall budget on *every* instance; the anytime pool
  spends that effort only where it pays, keeping a wide time margin (the
  previous run's heavier variant timed out in the final round).
- 24 self-made deep scrambles (25–45 moves): 24/24 solved and independently
  verified, byte-identical across two runs.

## Running locally

```sh
# input dir holds <id>/cube.txt per instance; answers land in <output>/<id>/solution.txt
MAKEFUN_INPUT_DIR=/path/to/input MAKEFUN_OUTPUT_DIR=/path/to/output node main.ts
```

With no environment variables set, the program defaults to `/input` and
`/output`, as in the grading sandbox.

## Licence

MIT — see `LICENSE`.
