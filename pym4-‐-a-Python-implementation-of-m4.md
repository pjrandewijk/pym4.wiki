# Welcome to the "new" pym4 wiki!

The "new" pym4 should not be confused the an "older" [pym4](https://github.com/luser/pym4), which is an unfinished early prototype. The "new" pym4 is a near-complete GNU m4 1.4 replacement, whereas the "older [pym4](https://github.com/luser/pym4) wouldn't be able to run [Circuit Macros](https://www.ece.uwaterloo.ca/~aplevich/Circuit_macros/) at all.

| | "Old" [pym4](https://github.com/luser/pym4) | "New" pym4 |
|---|---|---|
| Status | Last change 12 years ago, single author; written for Mozilla's `configure.in` | Active; written to run Circuit Macros |
| Python version | Python 2 only (uses `.next()`) | Python 3 |
| Builtins | 4: , `dnl`, `changequote`, `divert` | 40, covering what Circuit Macros needs (see below) |
| Macro arguments `$1`…`$9`, `$#`, `$@` | Not implemented (the source has a "TODO: implement argument substitution") | Implemented, including multi-digit `$10` and GNU's quoting of `$@` |
| Rescanning / nested expansion | Basic | , `dnl`, `changequote`, `divert` | 40, covering what Circuit Macros needs (see below) |
| Macro arguments `$1`…`$9`, `$#`, `$@` | Not implemented (the source has a "TODO: implement argument substitution") | Implemented, including multi-digit `$10` and GNU's quoting of `$@` |
| Rescanning / nested expansion | Basic | Ported from GNU m4 1.4.21's own source: pushback rescanning, words spanning input boundaries, blind builtins |
| Arithmetic and regex | None | `eval` with 32-bit C behaviour; GNU-style regexes with leftmost-longest matching |
| Error handling | "TODO: handle EOF without closing paren" | Clear errors, plus limits against runaway loops and timeouts |
| Tests | Small comparison harness | Unit tests, plus the whole corpus (below) |

"new" pym4's 40 builtins:
- **Macros:** , `pushdef`, `popdef`, , `ifdef`, `ifelse`, , `indir`, 
- **Quotes and comments:** `changequote`, `changecom`
- **Output:** `divert`, `undivert`, `divnum`, `dnl`, `m4wrap`, `m4exit`
- **Arithmetic:** `eval`, `incr`, `decr`
- **Strings:** , , `substr`, `translit`, `regexp`, `patsubst`, `format`
- **Files:** , `sinclude`
- **Diagnostics:** `dumpdef`, `errprint`, , `__line__`, `__program__`
- **Shell:** `syscmd`, `esyscmd` (deliberately disabled), 
- **Other:** `maketemp`, plus a no-op handler

Circuit Macros depends on `ifelse`, `eval`, `regexp`, `patsubst`, , `pushdef` and . The "old" pym4 has none of these, so it would fail on the first . The "new" pym4 was tested on 2,400+ [Circuit Macros](https://www.ece.uwaterloo.ca/~aplevich/Circuit_macros/) diagrams that I amassed while teaching at [DTU](https://engtech.dtu.dk/) and [SUN](https://www.su.ac.za/en/faculties/engineering/engineering). Every failure I traced came from the source files or [Circuit Macros](https://www.ece.uwaterloo.ca/~aplevich/Circuit_macros/) versions, not from m4 itself.

**"new" pym4's remaining differences from GNU m4:**
- `syscmd` and `esyscmd` are switched off on purpose (no shell commands).
- `__line__` always returns 0.
- Regex longest-match is approximated, and only for patterns containing `|`. That's enough for Circuit Macros.

The "old" pym4 is GPL-free (its own licence) but was deemed too incomplete to be worth building on. The "new" pym4 does what it set out to do - pre-process [Circuit Macros](https://www.ece.uwaterloo.ca/~aplevich/Circuit_macros/) diagramms.