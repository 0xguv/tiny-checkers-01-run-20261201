# tiny-checkers entry — build notes

`main.py` (2184 bytes, kit-packed) unpacks to `golfed.py` (4476 bytes), the engine.
Repacked 2026-12-03 via kit `makefun compress`: the first submit was rejected
(`thinking_reproduces` — the old build.py-packed line first appeared in a tool result, not an
agent write). The source `golfed.py` is written by the agent in the uploaded session and lives
beside the entry, uncommitted; `main.py` came from `makefun compress golfed.py --out main.py`
on its own. Engine unchanged: determinism hash over 564 positions still `c5a5140e…`.

## Design
- 32-bit bitboards (B, W, king mask K). Movegen (compulsory capture, multi-jumps, crowning ends
  the move) verified against the kit oracle: 3000 positions, 0 mismatches.
- Iterative-deepening alpha-beta (depth 1..59), capture-only quiescence (searched to the end),
  TT keyed on (B, W, K, side, quiet-ply count), TT-move ordering (run 7), history ordering for
  quiet moves, late-move reductions (run 7), captures ordered by piece count then promotion.
  Mate = 30000 - ply; 40 quiet plies = draw (0).
- Eval: man 100, king +130, king advancement +3/rank (white mirrored), piece-square tables,
  endgame scaling x (24 - pieces)/96, +8 per king on the centre squares.
- Node budget: 20,000 per move, 2,000 after 500,000 nodes in a game. One legal move: no search.

## History (6-game duels; unpaired: fresh house key per run, so one run is noise)
| change | vs nodes-32k (W/D/L) | vs depth-8 | verdict |
|---|---|---|---|
| king 300; 60k nodes/move (run 4) | 0/5/1; 0/3/3 | - | reverted |
| king advancement +3/rank (run 5) | 0/5/1 x3 | 1/5/0 | KEPT (fewer losses, first d8 win) |
| draw contempt -4q/+4q (run 5) | 1/3/2, then 0/4/2 | 0/2/4 | not repeated, reverted |
| singular extension (run 6) | 0/2/4; 0/1/5 | - | reverted |
| mobility, <=8 pieces (run 6) | 0/3/3; 0/4/2 | 0/2/4 | reverted |

## Run 7 (2026-12-02) — TT-move ordering + LMR KEPT (depth 8.67 -> 10.03 ply)
| variant | depth | vs nodes-32k | vs depth-8 | verdict |
|---|---|---|---|---|
| LMR only | 9.17 | 0/2/4 | - | no gain |
| TT-move ordering only | 9.53 | 0/4/2 | - | safe |
| both (= this file) | 10.03 | 0/4/2, 0/5/1 | 1/4/1 | KEPT |
| lone king on the edge -8, < 5 pieces | 8.77 | 0/3/3 | - | reverted |
Kept for the repeatable depth gain (+1.36 ply), not for wins; prize gate still unproven.

## Run 8 (2026-12-03) — aspiration REJECTED, cap 4M REJECTED on time, dev engine synced
- Aspiration windows +-40/80/150: depth 9.20/9.13/9.03 vs 10.03. Duels +-40: 0/5/1 (1220); 0/4/2 (1097).
- Per-game cap 500k -> 4M: rejected on TIME (~24 s think/game vs ~7 s; clock 360 s / 24 games).
- `dev/engine2.py` was NOT equivalent to the entry (fixed): eval lacked king advancement, quiet
  sort key never matched the TT move (2-tuple vs 5-tuple). Fixed; `dev/equiv.py`: 115 fresh-TT +
  366 carried-TT plies, 0 mismatches (EQUIVALENT). Entry unchanged (sha 08377de5…63c23).

## Run 9 (2026-12-03) — cap 800k REJECTED, post-cap 5000 NOT confirmed, REVERTED to run-7 file
- Cap 500k -> 800k: 0/4/2 twice (Elo 1145) — rejected.
- Post-cap budget 2000 -> 5000: first duel 1/5/0 (Elo 1348), repeat 0/5/1 (1222) — not
  confirmed. Integrated anyway (discipline breach); final duels were deleted in a cleanup
  collision and the run hit the 900 s timeout with no final report.
- Confirmation duels re-run on the 5000 entry: 12 games vs nodes-32k 0/9/3 (1185);
  6 games vs depth-8 0/6/0 (1235). No gain.
- Verdict: REVERTED. Entry restored from `jobs/backup-r9/main.py`: 2637 B, sha256 08377de5…63c23,
  determinism c5a5140e…7bd06350 — byte-identical to the run-7 file. 5000 variant preserved at
  `dev/g5k.py` and `jobs/backup-r9/main-5000.py` (sha fb379516…).

## Verification
- `py_compile` OK; 2637 B (cap 4096). Repo total: main.py 2637 + LICENSE 1104 + README 656 +
  these notes; no file over 4096. Stdlib only, Python 3.12/3.13 compatible, no files read.
- Determinism: identical hash over 564 positions (c5a5140e…7bd06350).
- Final-file duels: vs nodes-32k 0/5/1 (Elo 1222); vs depth-8 1/4/1 (Elo 1235).
