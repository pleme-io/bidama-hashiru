# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Moved names

| bidama | old | new | since |
|---|---|---|---|
| `hashiru` | `rc_call` | `hashiru::call_code` | 0.1.0 |
| `hashiru` | `run_exit` | `hashiru::run_status` | 0.1.0 |
| `hashiru` | `run_closures_exit` | `hashiru::run_status` | 0.1.0 |
| `hashiru` | `returns_var?` | `kuzushi::returns_var?` | 0.1.0 |
| `hashiru` | `mark_tail` | `kuzushi::mark_tail` | 0.1.0 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `hashiru` | 走る | to run — blue code that runs: kuzushi's A-normal form compiled to x86-64 instructions (kikaigo) in a static executable (erufu), every named value in a stack slot, a comparison as 1 or 0, an if as a compare and a jump, the value as the exit status; no other language in the path (`docs/PURE-BLUE.md` B3) | 2026-11-18 | KEEP | Swept 2026-11-18 with `rg --no-ignore -w -i` over ~/code/github/pleme-io: 0 hits; `kumitate` was taken (`NAMES.md`). Its own bidama over `kuzushi`, `kikaigo` and `kaaneru`, not a level of any. |
