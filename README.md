# skiplist

skiplist package contains the full Redis-like skiplist implementation in Go.:
- `node struct` - score, member, forward[], span[], backward.
- `Insert(score, member)` — maintains span[] so ranks can be computed in O(log n).
- `Remove(score, member)` — unlink with span adjustments and level shrinking.
- `GetRank(score, member)` — returns 0-based rank or -1 if missing.
- `GetByRank(rank)` — find element by index.
- `randomLevel()` — promotion function using p (default 0.25) and maxLevel (default 32).