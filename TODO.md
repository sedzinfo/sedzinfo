# TODO

Each repository keeps its own `TODO.md`. This one holds AGENTS.md, this profile, and what spans
several repositories.

## AGENTS.md

Line numbers as of 2026-12-15 (not committed yet).

- **The formulas question** (lines 132-135): "let me know if I am right" asks every agent the same
  question. The answer is yes: `@details` is the place, with LaTeX inside `\eqn{}` (in a
  sentence) or `\deqn{}` (on a line of its own); vignettes use `$...$` and `$$...$$`. rwf already
  does this (117 lines of formulas in 38 `@details` sections). The answer could replace the
  question, as it did for MIT.
- **Line length**: no rule since the style changed to tidyverse, and styler does not break long
  lines. In the PDF manual of rexplainerdashboard about 78 characters of code fit on a line, and
  13 lines of code in its examples run past the margin. A rule such as "Lines of at most 80
  characters, so code fits the page of a PDF", with the rule dropped in commit 3658ed5 that puts
  each argument of a long call on a line of its own, would keep code inside the page. The first
  line of the example's function (line 67, 91 characters) would then need breaking too, and so
  would its `@description` and `@return` lines (53 and 59: 149 and 115 characters), although line
  127 asks for short roxygen lines.
- **Examples that can't run**: "`@examples` that run" can't hold for an example that starts an
  app or shows a plotly figure, since R CMD check has no browser. rexplainerdashboard wraps those
  in `if (interactive())`; a line in AGENTS.md would make that the rule everywhere.
- **Renaming** (lines 17-18 and 166-167): "Ask me before ... renaming ... a released
  function" and "Rename functions outright" can be read as renaming without asking. Suggested
  wording: "Ask me before renaming a released function; once I agree, rename it outright".
- **README layout against the READMEs** (lines 142-147 and 148-150): every README checked has a
  `## Features` section, which the layout lacks; the layout has no place for `## Acknowledgments`,
  which golemcat and golemirt put after `## Development` and before `## References`; and the
  READMEs install from R-universe with `install.packages(..., repos = ...)`, while line 148 says
  READMEs install with pak. Suggested: write the layout and the install lines as the READMEs have
  them.
- **Scope** (line 3): it names R packages, Shiny apps and Quarto sites, but the file also has rules
  for shell_scripts (bash and PowerShell) and pwf (Python).
- **The First rule and settled choices** (line 7): say whether the choices this file already makes
  (each app keeps its own copy of shared functions, renames without aliases) are settled, so that
  the First rule is for new requests only.
- **Variable names in the example** (lines 78, 82 and 84): `table`, `df` and `plot` hide base R
  functions of the same name, which the tidyverse style guide advises against. Line 38 asks for
  `pkg::fun()` and `@importFrom`, which do the same job twice: with `pkg::`, listing the package
  under Imports in DESCRIPTION is enough.

## This repository

- The cards moved to `images/` (2026-12-14, not committed yet). After you push, check that the
  next daily run of `.github/workflows/rghcard.yml` writes the cards there and that the README
  shows them.

## Across repositories

- **License fields**: AGENTS.md says GPL-3, and most packages give `License: GPL-3`, but rwf gives
  `GPL (>= 3)` (GPL-3 or any later version), irtempirical `GPL (>= 2) + file LICENSE`, and
  rexplainerdashboard `MIT + file LICENSE` (in its own TODO.md). Check why irtempirical differs
  before changing it.
- **Typos in the other READMEs**: only this README was checked (2026-12-14). The R package
  `spelling` (`spelling::spell_check_files()`) finds misspelled words; slips like "real time"
  for "real-time" need reading.
