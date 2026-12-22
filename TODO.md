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
  (lines 234-240). Existing code is far from either: in `rwf/working_functions` 15% of the lines
  are over 80 characters and 8% over 90.
- **`pkg::fun()` and `@importFrom`** (line 42): they do the same job twice: with `pkg::`, listing
  the package under Imports in DESCRIPTION is enough. `@importFrom` can also hide a function of
  base R: golem's `get_golem_config()` calls `config::get()`, and `@importFrom config get` would
  turn every `get()` in the package into `config::get()`.
- **NEWS** (line 146): the heading says "READMEs, articles and NEWS", but no rule is about NEWS,
  and the file never had one. Write one (for example: every version bump gets an entry in
  `NEWS.md`) or take NEWS out of the heading.
- **Front matter of the vignettes pages** (line 253): 27 pages have more than `title`,
  `description` and `author`: `date` in 15 (the natural-disasters and Greek data pages among
  them), `shift-heading-level-by` in 10, `toc-depth` in 7, `subtitle` in 2, `lightbox` in 2 and
  `aliases` in 1. Either those pages lose the extra lines, or the rule allows keys that change how
  a page renders, such as `toc-depth` and `lightbox`.
- **The address on commits**: git still commits with an address that the address rule (line 174)
  keeps out of files, and GitHub shows it on every commit of a public repository. The account's
  noreply address in `git config --global user.email` on both PCs, with "Keep my email addresses
  private" and "Block command line pushes that expose my email" ticked in GitHub's Settings →
  Emails, would keep it off new commits; the first is off now (edits on github.com used the
  address on 2026-12-13). Old commits keep it unless their history is rewritten.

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
- **Install links that redirect** (found by `R CMD check --as-cran`, 2026-12-22): the install
  steps of all 16 READMEs (the 14 R packages, rwf's second README and pwf) link
  `https://git-scm.com/downloads`, which now redirects to the same address with a slash at the
  end, and `https://posit.co/download/rstudio-desktop/`, which now redirects to Posit's
  documentation (`https://docs.posit.co/ide/user/`, section "RStudio IDE OSS downloads"). The
  check gives a NOTE for them; it does not fail the workflows.
- **Mass renaming** (planned 2026-12-16): done for the 8 golem packages on 2026-12-17, from
  `~/Desktop/golem_renames.xlsx`. 139 of its 190 names changed (none in golemcat), outright and
  without aliases. Comments and notes follow the new names, and old NEWS entries stay as
  history. The `cat_` family stays; `drawdown_*` and `garch_*` became `compute_*`. Each
  package's commit "Rename functions to follow the naming rules" lists its renames. Left to do:
  - rwf and pwf need a table of their own: `excel_*` is the open family question there, and
    arguments such as `D` and `priorPar` and output names such as `Pi` can join, if wanted. Then
    one script for rwf (`working_functions` and tests), pwf and the vignettes' copies; then the
    tests, R CMD check, and `generate_package.R` for rwf. No package has S3 methods, so no
    rename breaks dispatch.
  - Names that were not on the sheet: the `TODO.md` of golemcrypto, golemmarkets and
    golemstockindices lists them, for you to decide.
  - The vignettes keep a copy of golemworldbank's `indicator_change()` under the old name (see
    the vignettes' `TODO.md`).
- **Addresses against the rule of 2026-12-17** (AGENTS.md, lines 174-182), checked in the 23
  repositories of my own in `~/GitHub` and in rexplainerdashboard. Left to do:
  - rexplainerdashboard (on GitHub only): its DESCRIPTION gives the Evalion address, and its
    `TODO.md` and `docs/TODO.md` write that address in a note. If it is my own repository, the
    Hotmail address goes in and the note goes; if it is Evalion's, the rule names it next to
    evalioncode and my360.
  - The CV and golemmarkets: their own `TODO.md` lists the files that still give the old address
    (the PDFs of release v2026.11, and golemmarkets' `golemindices.pdf`).
- **pkgdown builds**: each `generate_package.R` (golemmarkets' builds no site) and shell_scripts'
  `r/r_pkgdown_all.sh` run `pkgdown::build_site()` alone. With pkgdown 2.2.1 that leaves two
  problems:
  - `TODO.md` goes on the site: pkgdown makes a page of every `.md` file at the root but README,
    LICENSE, NEWS and `cran-comments.md` (`pkgdown:::package_mds()`), whatever `.Rbuildignore`
    says, and has no setting to leave one out. So `TODO.md` becomes `docs/TODO.html` (and
    `docs/TODO.md`), in `sitemap.xml` and the site's search. On 2026-12-22 ten sites published
    it: covid, golemcat, golemcrypto, golemenviro, golemeurostat, golemirt, golemstockindices,
    golemworldbank, rghcard and rsnp. golemmarkets, rexplainerdashboard and rrlpm have it in
    `docs/` but no live site. Decide all or none; for none, the scripts would move `TODO.md`
    aside while `build_site()` runs and put it back after. The `TODO.md` of golemstockindices
    and golemworldbank have an item on it too.
  - The pages of removed topics stay in `docs/reference/`, as they did after the renames until
    the rebuild of 2026-12-17 deleted them. `pkgdown::clean_site()` before `build_site()` would
    start `docs/` from nothing each time; it keeps only `CNAME` and `dev/`, so a file put in
    `docs/` by hand would go too.
- **Fonts of the Python games with Anaconda's Python** (found 2026-12-20): `python3` on this
  machine is Anaconda's (3.10.9, Tk 8.6.12). Its Tk sees only 60 old X fonts, none of the
  installed ones (Ubuntu, DejaVu Sans, Inter), so the games fall back to Helvetica and the arrow
  keycaps of pgliquidsort, pgblockfall and pgpipeconnect show "®". The system Python
  (`/usr/bin/python3`, Tk 8.6.14) sees all 720 fonts, picks Ubuntu, and the arrows show. Either
  the READMEs say to start the games with the system Python on Linux, or the games draw the
  arrows of the keycaps as lines on the canvas, so they show with any font.
