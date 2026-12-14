# TODO

Each repository keeps its own `TODO.md`. This one holds AGENTS.md, this profile, and what spans
several repositories.

## AGENTS.md

Line numbers as of 2026-12-14 (not committed yet).

- **The formulas question** (lines 84-86): "let me know if I am right" asks every agent the same
  question. The answer is yes: `@details` is the place, with LaTeX inside `\eqn{}` (in a
  sentence) or `\deqn{}` (on a line of its own); vignettes use `$...$` and `$$...$$`. rwf already
  does this (117 lines of formulas in 38 `@details` sections). The answer could replace the
  question, as it did for MIT.
- **Line length**: no rule since the style changed to tidyverse, and styler does not break long
  lines. In the PDF manual of rexplainerdashboard about 78 characters of code fit on a line, and
  13 lines of code in its examples run past the margin. A rule such as "Lines of at most 80
  characters, so code fits the page of a PDF", with the rule dropped in commit 3658ed5 that puts
  each argument of a long call on a line of its own, would keep code inside the page. The first
  line of the example (line 17, 91 characters) would then need breaking too.
- **Examples that can't run**: "`@examples` that run" can't hold for an example that starts an
  app or shows a plotly figure, since R CMD check has no browser. rexplainerdashboard wraps those
  in `if (interactive())`; a line in AGENTS.md would make that the rule everywhere.

## This repository

- The cards moved to `images/` (2026-12-14, not committed yet). After you push, check that the
  next daily run of `.github/workflows/rghcard.yml` writes the cards there and that the README
  shows them.

## Across repositories

- **Golem apps and the export rule**: AGENTS.md now asks to export every function, and its golem
  rule points to golemworldbank, whose modules are marked `@noRd`, as golem's templates make
  them. Functions marked `@noRd` (2026-12-14): golemeurostat 55, golemstockindices 49,
  golemcrypto 37, golemirt 26, golemcat 16, golemenviro 16, golemworldbank 13. Say whether apps
  are exempt; if not, each of these needs `@export`, full roxygen and examples.
- **License fields**: AGENTS.md says GPL-3, and most packages give `License: GPL-3`, but rwf gives
  `GPL (>= 3)` (GPL-3 or any later version), irtempirical `GPL (>= 2) + file LICENSE`, and
  rexplainerdashboard `MIT + file LICENSE` (in its own TODO.md). Check why irtempirical differs
  before changing it.
- **Typos in the other READMEs**: only this README was checked (2026-12-14). The R package
  `spelling` (`spelling::spell_check_files()`) finds misspelled words; slips like "real time"
  for "real-time" need reading.
