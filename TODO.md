# TODO

Each repository keeps its own `TODO.md`. This one holds AGENTS.md, this profile, and what spans
several repositories.

## AGENTS.md

Line numbers as of 2026-12-17.

- **Line length**: no rule since the style changed to tidyverse, and styler does not break long
  lines. In the PDF manual of rexplainerdashboard about 78 characters of code fit on a line, and
  13 lines of code in its examples run past the margin. A rule such as "Lines of at most 80
  characters, so code fits the page of a PDF", with the rule dropped in commit 3658ed5 that puts
  each argument of a long call on a line of its own, would keep code inside the page. The first
  line of the example's function (line 74, 91 characters) and its heat map (line 91, 93) would
  then need breaking too, and so would its `@description` and `@return` lines (60 and 66: 149 and
  115 characters), although line 136 asks for short roxygen lines. An 80-character rule would also
  break the banner of line 53 (90 `#`), while the banners that shell_scripts print have 80 `#`
  (lines 225-231). Existing code is far from either: in `rwf/working_functions` 15% of the lines
  are over 80 characters and 8% over 90.
- **`pkg::fun()` and `@importFrom`** (line 42): they do the same job twice: with `pkg::`, listing
  the package under Imports in DESCRIPTION is enough. `@importFrom` can also hide a function of
  base R: golem's `get_golem_config()` calls `config::get()`, and `@importFrom config get` would
  turn every `get()` in the package into `config::get()`.
- **NEWS** (line 146): the heading says "READMEs, articles and NEWS", but no rule is about NEWS,
  and the file never had one. Write one (for example: every version bump gets an entry in
  `NEWS.md`) or take NEWS out of the heading.
- **Front matter of the vignettes pages** (line 244): 27 pages have more than `title`,
  `description` and `author`: `date` in 15 (the natural-disasters and Greek data pages among
  them), `shift-heading-level-by` in 10, `toc-depth` in 7, `subtitle` in 2, `lightbox` in 2 and
  `aliases` in 1. Either those pages lose the extra lines, or the rule allows keys that change how
  a page renders, such as `toc-depth` and `lightbox`.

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
- **READMEs against the layout of 2026-12-17** (AGENTS.md, lines 151-160), from the 13 package
  READMEs in `~/GitHub`:
  - Titles: the layout asks for `# name: what it is`, as golemcat, golemmarkets, rghcard and
    rrlpm have it. rwf's README has only its name, and covid, golemcrypto, golemenviro,
    golemeurostat, golemirt, golemstockindices, golemworldbank and rsnp have a title without
    the name (`# Crypto Time Series Analyzer`).
  - golemenviro and golemeurostat call their features `## Tabs`; rrlpm has `## How it works` and
    `## Example` where the layout has `## Features` and `## Usage`.
  - `## Contributing` (golemcrypto, golemirt, golemstockindices) and `## License` (golemmarkets,
    rrlpm) have no place in the layout.
  - rrlpm has no R-CMD-check badge, because it has no R-CMD-check workflow, only
    `build-tarball.yml`.
- **Mass renaming** (planned, 2026-12-16): rename every function that breaks the naming rules
  (arguments too, if wanted, such as `D` and `priorPar`, and output names such as `Pi`), in
  every repository at once. Decide first how far the family exception reaches (`excel_*`,
  `drawdown_*`, `garch_*`, `cat_*`) and whether old names in comments and notes change too.
  Then a table of old and new names for approval, applied by one script to rwf
  (`working_functions` and tests), pwf, the apps' copies, READMEs, `_pkgdown.yml` and the
  vignettes; then the tests, R CMD check, and `generate_package.R` for rwf. No package has S3
  methods, so no rename breaks dispatch. A dry run of all the rules on a copy of golemcat
  (2026-12-17) renamed 13 functions and gave the same results, and its 89 tests and 24
  examples passed.
