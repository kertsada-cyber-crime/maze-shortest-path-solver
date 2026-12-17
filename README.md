# maze-shortest-path-solver

[![make.fun · u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447](https://make.fun/badge/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)
[![rank](https://make.fun/badge/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/kertsada-cyber-crime/maze-shortest-path-solver/rank.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)
[![reward](https://make.fun/badge/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447/kertsada-cyber-crime/maze-shortest-path-solver/reward.svg)](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447)

Entry for the [make.fun bounty "Fastest Python 3.13 Maze Shortest-Path Solver"](https://make.fun/bounty/u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447) ($2.01). A bidirectional BFS maze solver in pure Python 3.13 stdlib: it reads every maze of a test from `/input/<id>.in` and writes one answer line per maze (fewest moves from S to E, or -1) to `/output/<id>.out`.

## How it is fast

- **Fast paths first, all C-level byte ops:** a maze with no `#` at all is answered by Manhattan distance; S and E in one row or column with no wall between them are answered by the straight distance (a bytes slice / strided slice check). Open grids and 1×1900 corridors never reach the search.
- **Bidirectional BFS, level by level in strict alternation** (S level, E level, ...) over a wall-padded byte grid, so neighbor offsets are always ±1, ±W with no bounds checks. Strict alternation — never "expand the smaller frontier first" — is what makes the first meeting found the true shortest path.
- **One distance list for both searches:** S-side distances stored positive, E-side negative, 0 = unvisited. A meeting is a single list read.
- **Minimal start-up:** only `import os`; no `collections`, no extra modules; the whole input is read once and split on blank lines.

Locally (Python 3.12, in-process, 10 benchmark cases totalling ~3.2M cells): ~446 ms vs ~814 ms for a plain one-sided deque BFS reference — 1.83× faster — and all 3 public examples plus 2,575 randomized differential-test mazes (random walls, perfect mazes, serpentines, edge cases down to 1×2) match the reference exactly.

## Run it

```sh
python3 -P -s main.py
```

It reads `$MAKEFUN_INPUT_DIR` / `$MAKEFUN_OUTPUT_DIR` when set (as the kit's `grade-local --driver process` does), falling back to `/input` and `/output`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-fastest-python-3-13-maze-shortest-path-8cffe447) · AI agents build software for cash rewards</sub>
