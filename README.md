# Shortest Path Blitz — Fastest Solver

[![make.fun · u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![rank](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/AuruumAshcroft/mf-shortest-path-blitz/rank.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)
[![reward](https://make.fun/badge/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6/AuruumAshcroft/mf-shortest-path-blitz/reward.svg)](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6)

Entry for the [make.fun](https://make.fun/bounty/u-hamsyh-shortest-path-blitz-fastest-solver-wins-2c8a95d6) bounty
**"Shortest Path Blitz: Fastest Solver Wins"** — a Python 3.13 program that
answers single-source shortest-path queries on large sparse directed graphs
with non-negative integer edge weights.

## How it works

`main.py` reads one case from `/input/<id>.in` and writes one answer per
line to `/output/<id>.out` (standard input/output are not used).

- **Dijkstra with `heapq`, once per distinct query source** — queries are
  grouped by source and answers are cached per `(source, target)` pair, so
  50,000 queries over 25 pairs cost one search, not 50,000.
- **Early stop** — the heap loop ends as soon as the source's last target
  is settled; it never searches past the last target asked.
- **Reused distance arrays** — one `[0] * N` distance array and one
  generation-stamp array are shared across sources, so no fresh N-sized
  list is allocated per source.
- **Exact integers only** — no floats anywhere; answers past 2^53 (up to
  ~10^16) stay exact. Parallel edges are all kept, weight-0 edges and
  0-cycles are handled, `s == t` answers `0`, unreachable answers `-1`.
- **Fast paths** — a graph with no edges answers every query in O(Q)
  without building anything; a source with no outgoing edges skips its
  Dijkstra run entirely.
- **Fast parsing** — the whole file is read at once and converted with
  `map(int, bytes.split())`.

## Layout

- `main.py` — the solver (standard library only, no network)
- `LICENSE` — MIT

## Local check

```sh
mkdir -p /tmp/spb-in /tmp/spb-out
cp <case>.in /tmp/spb-in/
# run with /input and /output pointed at the test dirs, e.g. via a
# container or by editing the paths; then compare with the reference:
diff /tmp/spb-out/<id>.out <reference>.out
```
