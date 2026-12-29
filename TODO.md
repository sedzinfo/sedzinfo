# TODO

Each repository keeps its own `TODO.md`. This one holds AGENTS.md, this profile, and what spans
several repositories.

## AGENTS.md

Line numbers as of 2026-12-28.

- **`pkg::fun()` and `@importFrom`** (line 48): they do the same job twice: with `pkg::`, listing
  the package under Imports in DESCRIPTION is enough. `@importFrom` can also hide a function of
  base R: golem's `get_golem_config()` calls `config::get()`, and `@importFrom config get` would
  turn every `get()` in the package into `config::get()`.
- **Front matter of the vignettes pages** (line 269): three pages have a key that the rule doesn't
  allow: `lightbox` on ILLUSTRATION_BRAIN_SECTIONS and ILLUSTRATION_CHAOS (a click opens a figure
  larger), and `aliases` on ILLUSTRATION_AI_LAYOFFS (links to the page's old address still work).
  Either the pages lose these lines, or the rule allows them.
- **The address on commits**: git still commits with an address that the address rule (line 185)
  keeps out of files, and GitHub shows it on every commit of a public repository. The account's
  noreply address in `git config --global user.email` on both PCs, with "Keep my email addresses
  private" and "Block command line pushes that expose my email" ticked in GitHub's Settings →
  Emails, would keep it off new commits; the first is off now (edits on github.com used the
  address on 2026-12-13). Old commits keep it unless their history is rewritten.

## Across repositories

- **Long example lines of internal helpers**: AGENTS.md limits the lines of `@examples` to 80
  characters (lines 42-47). In functions with `@noRd`, 31 lines are longer (2026-12-29):
  golemeurostat 13, golemmarkets 6, golemirt 4, golemcat, golemenviro, golemstockindices and
  golemworldbank 2 each. They are in no help page or PDF manual. Decide whether to break them
  now, or each one when its function changes.
- **License fields**: AGENTS.md says GPL-3, and most packages give `License: GPL-3`, but rwf gives
  `GPL (>= 3)` (GPL-3 or any later version) and irtempirical `GPL (>= 2) + file LICENSE`. Check
  why irtempirical differs before changing it.
- **Typos in the other READMEs**: only this README was checked (2026-12-14). The R package
  `spelling` (`spelling::spell_check_files()`) finds misspelled words; slips like "real time"
  for "real-time" need reading.
- **READMEs against the layout of 2026-12-17** (AGENTS.md, lines 162-171), from the 13 package
  READMEs in `~/GitHub`:
  - Titles: the layout asks for `# name: what it is`, as golemcat, golemmarkets, rghcard and
    rrlpm have it. rwf's README has only its name, and covid, golemenviro, golemirt,
    golemworldbank and rsnp have a title without the name (`# Standard Normal Plot`).
  - golemenviro calls its features `## Tabs`; rrlpm has `## How it works` and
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
  - Names that were not on the sheet, for you to decide: `about_text()` of golemenviro, which is
    `get_about_text()` in golemcrypto and golemstockindices, and the arguments and objects that
    the `TODO.md` of golemstockindices and golemmarkets list.
- **Addresses against the rule of 2026-12-17** (AGENTS.md, lines 185-193), checked in the 23
  repositories of my own in `~/GitHub` and in rexplainerdashboard. Left to do:
  - rexplainerdashboard (on GitHub only): its DESCRIPTION gives the Evalion address, and its
    `TODO.md` and `docs/TODO.md` write that address in a note. If it is my own repository, the
    Hotmail address goes in and the note goes; if it is Evalion's, the rule names it next to
    evalioncode and my360.
  - golemmarkets: its own `TODO.md` lists the file that still gives the old address
    (`golemindices.pdf`).
- **Charts that stay 700 px wide in golemeurostat, golemirt and golemworldbank** (found
  2026-12-29): leave a tab while its chart is loading, and the chart has plotly's default width
  when you come back, on a phone about twice as wide as the screen. golemcrypto and
  golemstockindices have a short script for it in `add_external_resources()` (`R/app_ui.R`), which
  also works in these three when it is added to the open page. In
  `sedzinfo.github.io/shiny/dark_mode.js`, which they load, it would work without deploying them
  again. golemenviro loads that file too, and was not checked: it needs its Prometheus server.
- **pkgdown builds**: each `generate_package.R` (golemmarkets' builds no site) and shell_scripts'
  `r/r_pkgdown_all.sh` run `pkgdown::build_site()` alone. With pkgdown 2.2.1 that leaves two
  problems:
  - `TODO.md` goes on the site: pkgdown makes a page of every `.md` file at the root but README,
    LICENSE, NEWS and `cran-comments.md` (`pkgdown:::package_mds()`), whatever `.Rbuildignore`
    says. So `TODO.md` becomes `docs/TODO.html` (and `docs/TODO.md`), in `sitemap.xml` and the
    site's search. Ten sites publish it: covid, golemcat, golemcrypto, golemenviro,
    golemeurostat, golemirt, golemworldbank, rexplainerdashboard, rghcard and rsnp. golemmarkets
    and rrlpm have it in `docs/` but no live site. To leave it out, copy `redirects:` from
    golemstockindices' `_pkgdown.yml`: it makes the page a link to the home page and keeps it out
    of the sitemap and the search. Then delete `docs/TODO.md` once, and after a
    `pkgdown::build_home()` alone, run `pkgdown::build_redirects()` too. Decide for which sites.
    golemcrypto and golemworldbank have an item on it in their `TODO.md`.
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
