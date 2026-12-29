# My writing style

How I write code and documentation in all my repositories.
Follow it in everything new you write, and in every existing function you change: the whole
function then follows it, except its name: a rename needs my OK. Leave the rest of the existing
code and text as it is: don't reformat it. A section named after a language or a repository
applies only there.

## First rule

- If I ask for something that is bad practice, or that would make the code harder to maintain or
  less elegant, warn me before you do it: say what is wrong with it and what you would do instead.
  Choices this file makes are settled: don't warn about them again.

## Working with me

- Never push: don't run `git push` or anything else that sends commits to GitHub, even when a fix
  takes effect only once it is pushed. Tell me, and I push it myself.
- Leave your changes uncommitted. Don't make branches or pull requests unless I ask.
- Ask me before a step that is hard to undo or that others will see, such as renaming a repository
  or a released function, making a repository public or publishing a release.
- Ask me before you delete anything that was there before you started: files, data, functions,
  notes, comments or commented-out code, even when nothing seems to use them. Some of it is work I
  haven't published yet. Changing lines for a change I asked for is not deleting. List what looks
  useless in `TODO.md` and let me decide.
- Every repository has a `TODO.md` at its root; if one is missing, make it, and in an R package
  list it in `.Rbuildignore` too. When you work in a repository, read it when you start and write
  in it the problems you find, even ones you don't fix. It lists only what remains to be done, so
  everything done comes out of it, without asking: what you did, and what I or another session
  did. When part of an item is done, write only the part that is left, not what was done. It keeps
  no record of past work, such as what was fixed, checks that found nothing wrong, or a list of
  changes with "Left:" at the end. Items that wait for a step, such as a rebuild, often stay
  after it ran: check them when you start. Before you finish, check that it is up to date.
- Every repository has a `.gitignore`, even if nothing in it needs ignoring, and it lists `.RData`
  and `.Rhistory`, so R session files are never committed. A new repository gets both lines too.
  When a `.gitignore` is missing, or lacks one of these lines, add it without asking.
- My code is in `~/Documents/GitHub`: look only there. Don't list, search or read my other folders
  and drives unless I explicitly tell you to: it wastes time.

## R code

- Format R code with `styler::tidyverse_style()`, for example
  `styler::style_text(text = code, style = styler::tidyverse_style)`: spaces around operators and
  after commas; in ggplot2, ` +` ends the line and the next layer is indented two spaces. styler
  leaves three things to you: `TRUE` and `FALSE` in full, not `T` and `F`; an explicit `return()`
  at the end of a function; and breaking the lines of `@examples` that are over 80 characters, so
  that they stay inside the page of the PDF manual.
- Functions of other packages are called as `pkg::fun()` and listed in `@importFrom`. Golem apps
  import shiny whole (`@import shiny`), so their functions may call shiny with or without
  `shiny::`, but their examples write `shiny::`: loading an app's package doesn't attach shiny, and
  users should be able to run the examples once they load it. Column names that ggplot2 uses are
  set to `NULL` at the top, as `var1 <- var2 <- value <- NULL` below.
- Several results come back as a named list, usually named `result`.
- Function arguments are named explicitly in examples and documentation:
  `myfunction(argument_1 = "something", argument_2 = "something_else")`, not
  `myfunction("something", "something_else")`. Inside functions, name the arguments when you call
  our own functions, such as rwf's: it helps me debug. Calls to base R and other packages needn't
  be named there.
- Sections of a file start with a banner: a line of 90 `#`, the title in capital letters as in
  `# CORRELATION MATRIX`, and another line of 90 `#`.
- Each function starts with the same banner, with its `@title` in capital letters as the title,
  such as `# REPORT CORRELATION MATRIX` for the example below: it helps me read the file. It comes
  right after the `}` of the function before, with no blank line, and the roxygen block starts on
  the line after it.

An example, with its help page:

```r
#' @title Report correlation matrix
#' @description Computes correlations with p values and confidence intervals, plots them, and writes them to an Excel file when \code{file} is given.
#' @param x matrix or dataframe
#' @param y a second matrix or dataframe with the same number of rows as x
#' @param method "pearson", "spearman" or "kendall"
#' @param alpha alpha level of confidence intervals
#' @param file output filename, without extension
#' @return list of the correlation results (\code{result}), the means (\code{table}) and the heat map (\code{plot})
#' @importFrom psych corr.test
#' @importFrom ggplot2 ggplot aes geom_tile theme_bw
#' @importFrom openxlsx write.xlsx
#' @keywords correlation
#' @export
#' @examples
#' report_correlation(x = mtcars[, 1:3])
report_correlation <- function(x, y = NULL, method = "pearson", alpha = .05, file = NULL) {
  var1 <- var2 <- value <- NULL
  for (i in seq_len(ncol(x))) {
    x[, i] <- as.numeric(x[, i])
  }
  result <- psych::corr.test(x, y, method = method, alpha = alpha)
  if (length(result$n) == 1) {
    names(result$n) <- "n"
  } else {
    result$n <- data.frame(result$n)
  }
  means <- data.frame(
    variable = colnames(x),
    mean = colMeans(x)
  )
  correlations <- as.data.frame(as.table(result$r))
  names(correlations) <- c("var1", "var2", "value")
  heat_map <- ggplot2::ggplot(correlations, ggplot2::aes(x = var1, y = var2, fill = value)) +
    ggplot2::geom_tile(color = "white") +
    ggplot2::theme_bw(base_size = 10)
  if (!is.null(file)) {
    filename <- paste0(file, ".xlsx")
    openxlsx::write.xlsx(result$r, file = filename, rowNames = TRUE)
  }
  result <- list(result = result, table = means, plot = heat_map)
  return(result)
}
```

### Names

- Function names start with a lowercase verb, snake_case, such as `compute_`, `plot_`, `report_`,
  `generate_` or `get_`. Words are joined with `_`, never `.` (`plot_something`, not
  `plot.something`). All function names and variables are lowercase.
- As in rwf, the verb says what you get back, and what the function works on comes after the verb:
  `compute_` numbers or tables (`compute_cohens_d()`), `plot_` a chart or picture
  (`plot_boxplot()`; charts are `plot_`, not `draw_`), `report_` an analysis written out as data
  frames, tables, plots and xlsx files (`report_correlation()`), `generate_` new data, matrices or
  strings (`generate_data()`), `get_` data from elsewhere, such as an API, a website or a file
  (`get_indicator()`). Other verbs are fine when they say what you get back, such as `check_` for
  a table of checks or `tidy_` for tidied data. A `report_` function should return a list of
  results and, when `file` is not `NULL`, write an Excel file.
- The exceptions:
  - a family of related functions can share a prefix instead: `str_` for text helpers that
    manipulate strings, as in stringr (`str_pad()`, `str_wrap()`), and `operation_` for set
    operations (`operation_and()`, `operation_or()`);
  - inside a golem package, golem's naming comes before any naming rule in this file, for example
    `app_ui()`, `app_server()`, `run_app()`, `mod_<name>_ui()` and `mod_<name>_server()`;
  - in Shiny apps, a small tag that the pages share is named for what it returns, as Shiny does with
    `fluidPage()` and `actionButton()`: `shared_css()`, `summary_card()`, `analytics_footer()`.
    Tables and texts start with a verb: `generate_drawdown_table()`, `generate_volatility_text()`.

## Help pages (roxygen) and exports

- Export every function that is useful on its own; helpers that only serve another function stay
  internal. But when possible, write functions that can be exported: as in rwf, each function
  should contribute something, and users should be able to run every function with a help page,
  and its examples, once they load the package.
- Every exported function has full roxygen, as in the example: `@title`, `@description`, `@param`
  for each argument, `@return`, `@examples` that run, and `@export`. An example that starts an app
  or opens a browser goes inside `if (interactive())`. An internal helper gets the same block, with
  `@noRd` in place of `@export`: its examples show a maintainer how to call it. R CMD check doesn't
  run examples under `@noRd`, so update them by hand when the helper changes.
- Each roxygen line is short and plain. `@title`: a few words, verb first, no period.
  `@description`: one sentence that starts with a verb, such as "Computes" or "Generates".
  `@param` and `@return`: a lowercase phrase, no period.
- Rd markup (`\code{}`, `\link{}`) or Markdown, as the `Roxygen:` line of DESCRIPTION says. rwf
  uses Rd markup (`markdown = FALSE`).
- If possible, write down the formulas the functions use in mathematical notation, in `@details`
  of the roxygen documentation and in the vignettes: in roxygen, LaTeX inside `\eqn{}` within a
  sentence and `\deqn{}` on a line of its own; in vignettes, `$...$` and `$$...$$`. I think this
  is important for reproducibility and transparency of the methods used.

## READMEs and articles

- American spelling: color, standardized, modeling, analyze, center, behavior.
- Short and plain: short sentences and everyday words. Say what a thing does and how to use it,
  without sales language. Write more only where a reader needs it, such as the steps of a setup.
- The README of every R package has the same layout: `# name: what it is`, such as
  `# golemcat: an adaptive Big Five personality test`; a line of links (the live app, the
  Help pages); `## What it does`; `## Features`, if there is more to tell; `## Installation` in
  steps (1. Install R, 2. Install RStudio or Positron, 3. Install the package: from R-universe
  (recommended), GitHub, the release tarball or a clone); `## Usage`; `## Screenshots`, if there
  is something to show; `## Development`, `## Acknowledgments` and `## References`, if it has
  them; then, at the end, the badges in this order: R-universe, Stars, Watchers, Repo Size, Open
  Issues, Forks, Last Commit, Contributors, License, Workflow Status, R-CMD-check. Sections of the
  package's own go where a reader needs them: a setup step, such as an API key, before `## Usage`,
  and its data after `## Screenshots`.
- READMEs install from R-universe with `install.packages()`, with `repos` set to
  `https://sedzinfo.r-universe.dev` and `https://cloud.r-project.org`, and otherwise with pak:
  `pak::pak("sedzinfo/<repo>")` from GitHub, `pak::pak("url::<link>")` for the release tarball and
  `pak::local_install()` in a clone. The tarball link has the version in it, so a version bump
  updates the README in the same change.
- rwf has two READMEs, `README.md` and `rwf/README.md`: keep them the same.

## Packages, apps and sites

- I am the only author. Others are thanked in an `## Acknowledgments` section, the About tab of an
  app or the help page; in DESCRIPTION they get the role `ctb`, or `c("ctb", "cph")` for code that
  was adapted, never `aut`. They are not in the citation, but citing their papers in a references
  list is the right thing to do.
- Wherever a file gives my email address, it is `dzacharatos@hotmail.com`: DESCRIPTION,
  `pyproject.toml`, the CV, READMEs, apps and sites. In DESCRIPTION it goes in `Authors@R`, and
  in `Maintainer` where the file has that line. No other email address of mine goes into a
  repository, not even in a note saying not to use it. SSH logins such as `user@host` and the
  addresses of other people stay as they are.
- To change my address, change the source, such as DESCRIPTION or `cv.xlsx`. The files built from
  it (`man/`, `docs/`, PDFs) follow at their next build; until then, `TODO.md` lists them, without
  the old address. The repositories of the evalioncode organization and my360 keep the addresses
  they have.
- Mention the data and code of others in the Acknowledgments too, and check that we have the
  license to publish them. I publish under GPL-3. Code and data under MIT can go into a GPL-3
  package: keep their MIT copyright notice and license text with them, for example in
  `inst/COPYRIGHTS`, and credit their author as `c("ctb", "cph")`.
- My projects are not publications: don't suggest DOIs, Zenodo, JOSS or other publishing extras.
  The CITATION.cff files stay as they are.
- Don't add LinkedIn to my sites or their markup. Sites and apps work on phones too.
- Once I agree to rename a function, rename it outright: keep the old name as a deprecated alias
  only if other people use the package. For now I think nobody uses my packages.

## Shiny apps

- Shiny apps follow the golem layout of golemworldbank: `app_ui.R`, `app_server.R`, `run_app.R`,
  one `mod_*.R` per tab, `fct_*.R` for logic and plots, and `utils_helpers.R`. Each app stays
  independent in its R code and keeps its own copy of the functions it shares with other apps.
- The apps share one stylesheet on purpose, `sedzinfo.github.io/shiny/apps.css`, so a change to it
  changes every app. Each app loads it with `shared_css()`; it is not copied into the apps. Its
  first section names the colors (`--sedz-bg-dark`, `--sedz-text-dark`, `--sedz-accent-dark`,
  `--sedz-accent-light` and the others). The stylesheets of the apps use these names, not new
  color codes, and a new color gets a name there first.
- The pkgdown sites of the packages share a stylesheet too, `sedzinfo.github.io/pkgdown/sites.css`,
  so a change to it changes every site, with no rebuild. Each package's `pkgdown/extra.css` imports
  it at the top; only rules for that site alone go below the import.
- In every app, links are dark orange in light mode (`--sedz-accent-light`) and yellow in dark mode
  (`--sedz-accent-dark`). In dark mode other colored text is yellow too, but colors that tell the
  series of a chart apart stay as they are. Buttons keep each app's own color, set in R with
  `bslib::bs_theme(primary = ...)` rather than in a stylesheet, because bslib needs the color
  itself, not a name from `apps.css`.

## rwf

- I work on rwf's R code only in `rwf/working_functions`, and I copy the changes to `rwf/rwf/R`
  myself: `generate_package.R` copies the files and runs `document()`, which remakes `rwf/rwf/man`.
  Don't edit or copy files into `rwf/rwf/R` or `rwf/rwf/man`. To test a change, install a copy of
  the package outside the repository.
- Normally, work only in `rwf/working_functions`, and in `rwf/rwf/tests/testthat` for the tests.
  A fix in rwf goes into pwf too, without asking me (see pwf). Change the copies of rwf in
  vignettes only when I ask.
- Never delete anything in `rwf/working_functions` (functions, comments, notes or commented-out
  code) unless I tell you to delete that exact thing: some of it is notes I need. If something
  there looks useless, list it in `TODO.md`.

## pwf

- pwf is the Python port of rwf, and rwf is the original. Use rwf's names exactly: functions,
  arguments and output columns. When the results differ, R is right.
- Every fix in rwf goes into pwf too, in the same task, without asking me. That includes renames,
  a misspelled name among them: once I agree to a rename in rwf, pwf follows it.

## shell_scripts

- Each script comes as a bash `.sh` and a PowerShell `.ps1` with the same arguments, output and exit
  codes, so it runs on Linux and Windows. Copy the patterns of the existing pairs.
- A `.ps1` file is plain ASCII and works in both Windows PowerShell 5.1 and PowerShell 7.
- Every part of what a script prints starts with a banner: a line of 80 `#`, so that it fits a
  terminal, and the part's title under it, such as a repository, a package, a machine or a step.
  The last part is `Summary`. Never `===`, and no line under the title: the line shows where each
  part starts, and nothing comes between the title and what it is about. `banner` in
  `lib/helpers.sh` and `Write-Banner` in `lib/helpers.ps1` print it; a script sent to another
  machine over ssh keeps its own copy of `banner`. The sections of an R file are different: a
  line before and after their title (see R code).
- A script that works through several things, such as repositories, packages or machines, ends its
  `Summary` with a table of how many succeeded, how many failed and for how many nothing was done.
  What failed makes the exit code 1. `totals` in `lib/helpers.sh` and `Write-Totals` in
  `lib/helpers.ps1` print the table. Scripts that only report what they find have none.
- Scripts that run once go in `setup/`, which is not on the PATH.
- Each script gets a row in the README's table and a section of its own.

## vignettes

- Plots fill the text width: `quarto/_shared/_figures.yml` makes them 7 in wide. In a chunk, change
  only `fig.height`. Hand-made ggplots use `base_size` 10 or more, text size 8 or more and
  `geom_text` size 2.8 or more.
- Axis titles are lowercase, apart from names and acronyms: "father's height (inches)", "growth
  of real GDP (%)".
- The front matter of a page has only `title`, `description` and `author`. The one exception is
  `toc-depth: 4` on the six `cat_irt_eap/eap_*.Rmd` pages: it keeps their `####` headings in the
  table of contents.
- A page may list where its data come from under a heading of its own, such as `## Sources` or
  `## Data source`, instead of the Acknowledgments. A heading that thanks others is
  `Acknowledgments`, plural.
- A page sources `code_rwf.R` only when it calls rwf functions.
- Render the sites locally with `render.R` before I push, so CI doesn't have to run pages again.
