# TODO

Each repository keeps its own `TODO.md`. This one holds AGENTS.md, this profile, and what spans
several repositories.

## AGENTS.md

Line numbers as of 2026-12-16 (not committed yet).

- **Line length**: no rule since the style changed to tidyverse, and styler does not break long
  lines. In the PDF manual of rexplainerdashboard about 78 characters of code fit on a line, and
  13 lines of code in its examples run past the margin. A rule such as "Lines of at most 80
  characters, so code fits the page of a PDF", with the rule dropped in commit 3658ed5 that puts
  each argument of a long call on a line of its own, would keep code inside the page. The first
  line of the example's function (line 72, 91 characters) and its heat map (line 89, 93) would
  then need breaking too, and so would its `@description` and `@return` lines (58 and 64: 149 and
  115 characters), although line 134 asks for short roxygen lines. An 80-character rule would also
  break the banner of line 51 (90 `#`), while the banners that shell_scripts print have 80 `#`
  (lines 217-223). Existing code is far from either: in `rwf/working_functions` 15% of the lines
  are over 80 characters and 8% over 90.
- **README layout against the READMEs** (lines 149-154 and 155-157): every README checked has a
  `## Features` section, which the layout lacks; the layout has no place for `## Acknowledgments`,
  which line 162 asks for and golemcat and golemirt put after `## Development` and before
  `## References`; and the READMEs install from R-universe with
  `install.packages(..., repos = ...)`, while line 155 says READMEs install with pak. Suggested:
  write the layout and the install lines as the READMEs have them.
- **Scope** (line 3): it names R packages, Shiny apps and Quarto sites, but the file also has rules
  for shell_scripts (bash and PowerShell) and pwf (Python).
- **The First rule and settled choices** (line 8): say whether the choices this file already makes
  (each app keeps its own copy of shared functions, renames without aliases) are settled, so that
  the First rule is for new requests only.
- **`pkg::fun()` and `@importFrom`** (line 40): they do the same job twice: with `pkg::`, listing
  the package under Imports in DESCRIPTION is enough.
- **NEWS** (line 144): the heading says "READMEs, articles and NEWS", but no rule is about NEWS,
  and the file never had one. Write one (for example: every version bump gets an entry in
  `NEWS.md`) or take NEWS out of the heading.
- **Front matter of the vignettes pages** (line 232): 27 pages have more than `title`,
  `description` and `author`: `date` in 15 (the natural-disasters and Greek data pages among
  them), `shift-heading-level-by` in 10, `toc-depth` in 7, `subtitle` in 2, `lightbox` in 2 and
  `aliases` in 1. Either those pages lose the extra lines, or the rule allows keys that change how
  a page renders, such as `toc-depth` and `lightbox`.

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
- **Color codes in app stylesheets**: AGENTS.md says the apps' stylesheets use the color names of
  `apps.css`, but golemenviro (`custom.css`: `#c9302c`, `#F8F8F8`; `dark_mode.css`: `#ff6b6b`,
  `#888`) and golemirt (`dark_mode.css`: `#fff`, and `#6ea8fe` twice) write color codes.
- **Examples against the rules of 2026-12-16**: AGENTS.md now asks examples to write `shiny::`,
  but the exported module examples of golemmarkets call `reactive()` without it (`mod_about.R`,
  `mod_drawdowns.R`, `mod_returns_calendar.R`, `mod_seasonality.R`, `mod_volatility.R`,
  `utils_download.R`), and so do 24 example lines of golemcrypto and golemstockindices modules;
  golemcat and golemworldbank wrap `run_app()` in `\dontrun{}` rather than `if (interactive())`.
  Each follows the rules when it next changes.
- **Mass renaming** (planned, 2026-12-16): rename every function that breaks the naming rules
  (arguments too, if wanted), in every repository at once. Decide first how far the family
  exception reaches (`excel_*`, `drawdown_*`, `garch_*`) and whether old names in comments and
  notes change too. Then a table of old and new names for approval, applied by one script to rwf
  (`working_functions` and tests), pwf, the apps' copies, READMEs, `_pkgdown.yml` and the
  vignettes; then the tests, R CMD check, and `generate_package.R` for rwf. No package has S3
  methods, so no rename breaks dispatch.
