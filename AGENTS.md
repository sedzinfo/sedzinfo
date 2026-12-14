# My writing style

How I write code and documentation in my repositories: R packages, Shiny apps and Quarto sites. Follow it in
everything new you write. Leave existing code and text that you aren't asked to change as it is:
don't reformat it.

## R code

- Format R code using `styler::tidyverse_style()`
                      `styler::style_text(text = code, style = styler::tidyverse_style)`:
  - spaces around operators, and after commas;
  - in ggplot2, ` +` ends the line and the next layer is indented two spaces.
- styler leaves these to you: `TRUE` and `FALSE` in full, not `T` and `F`, and an explicit
  `return()` at the end of a function.

```r
report_correlation <- function(x, y = NULL, method = "pearson", alpha = .05, file = NULL) {
  Var1 <- Var2 <- value <- NULL
  result <- psych::corr.test(x, y, method = method, alpha = alpha)
  if (length(result$n) == 1) {
    names(result$n) <- "n"
  } else {
    result$n <- data.frame(result$n)
  }
  for (i in seq_len(ncol(x))) {
    x[, i] <- as.numeric(x[, i])
  }
  table <- data.frame(
    variable = names(x),
    mean = colMeans(x)
  )
  plot <- ggplot(df, aes(x = Var1, y = Var2, fill = value)) +
    geom_tile(color = "white") +
    theme_bw(base_size = base_size)
    result <- list(result = result, table = table, plot = plot)
  return(result)
}
```

- Function names start with a lowercase verb, snake_case: `compute_`, `plot_`, `report_`, `generate_` 
   except `str_` which denotes a string manipulation , `get_`.
   Charts are `plot_`, not `draw_`. Words are joined with `_`, never `.`: `plot_something`,
  not `plot.something`.
  - all function names and variables are lowercase
  - As in rwf, the verb says what you get back: `compute_` numbers or tables (`compute_cohens_d()`),
    `plot_` a chart or picture (`plot_boxplot()`), `report_` an analysis written out as dataframes tables plots and xlsx files
    usually if not always `report_` returns or should return a list of results and an excel file if not `file = NULL`
    (`report_correlation()`), `generate_` new data, matrices or strings (`generate_data()`).
    What the function works on comes after the verb.
  - A family of related functions can share a prefix instead: `str_` for text helpers, as in
    stringr (`str_pad()`, `str_wrap()`), or `operation_` for set operations (`operation_and()`,
    `operation_or()`).
- Functions of other packages are called as `pkg::fun()` and listed in `@importFrom`. Column names
  that ggplot2 uses are set to `NULL` at the top, as `Var1 <- Var2 <- value <- NULL` above.
- Several results come back as a named list usuall named result.
- Sections of a file start with a banner of 90 `#`:

```r
##########################################################################################
# CORRELATION MATRIX
##########################################################################################
```

- Keep commented-out code and notes: cleanups don't delete them unless they are clearly useless. If you remove something, list it in `TODO.md` and let me
  decide.

## Help pages (roxygen)

Every function, internal ones too, has full roxygen: `@title`, `@description`, `@param` for each
argument, `@return`, `@examples` that run, and `@export` or `@keywords internal`. Each line is short
and plain:

Try to export all functions so users can run the examples when they load the package.
I prefer all functions to be exported as in rwf each function should contribute something and I usually try to avoid internal functions.

If possible try to write down the formulas in mathematical notation used by the functions in roxygen documentation
I think this can be done in `@details` (let me know if i am right) and in the vignettes. I think this is important for reproducibility and transparency of the methods used.  

```r
#' @title Report correlation matrix
#' @description Computes correlations with p values and confidence intervals, and writes them to an Excel file.
#' @param x matrix or dataframe
#' @param method "pearson", "spearman" or "kendall"
#' @param file output filename, without extension
#' @return list of the correlation tables
#' @importFrom psych corr.test
#' @keywords correlation
#' @export
#' @examples
#' report_correlation(x = mtcars[, 1:3])
```

- `@title`: a few words, verb first, no period.
- `@description`: one sentence that starts with a verb, such as "Computes" or "Generates".
- `@param` and `@return`: a lowercase phrase, no period.
- Rd markup (`\code{}`, `\link{}`) or Markdown, as the `Roxygen:` line of DESCRIPTION says. rwf
  uses Rd markup (`markdown = FALSE`).

## READMEs, articles and NEWS

- American spelling: color, standardized, modeling, analyze, center, behavior.
- Short and plain: short sentences and everyday words. Say what a thing does and how to use it,
  without sales language. Write more only where a reader needs it, such as the steps of a setup.
- The README of every package has the same layout: `# name`; a line of links (the live app, the
  Help pages); `## What it does`; `## Installation` in steps (1. Install R, 2. Install RStudio or
  Positron, 3. Install the package: from R-universe, GitHub, the release tarball or a clone);
  `## Usage`; `## Screenshots`; then the badges, the R-universe badge first.

## Examples in documentation
- functions arguments are defined explicitly in examples and documentation
`myfunction(argument_1 = "something", argument2 = "something_else")`
not
`myfunction("something","something_else")`

## Repositories

- Every repository has a `.gitignore`, even if nothing in it needs ignoring.
- The `.gitignore` of every repository lists `.RData` and `.Rhistory`, so R session files are never
  committed. A new repository gets both lines too.
- Every repository has a `TODO.md` at its root. When you work in a repository, write the problems
  you find there, even ones you don't fix. The file lists only what remains to be done: when you
  fix a problem, take it out, and if part of it is left, write that part. Keep the file up to date
  before you finish, and read it when you start. If a repository has no `TODO.md`, make one.

## Working with me

- Never push. Don't run `git push` or anything else that sends commits to GitHub, even when a fix
  takes effect only once it is pushed: tell me, and I push it myself.
- Leave your changes uncommitted.
- Ask me before a step that is hard to undo or that others will see, such as renaming a repository
  or a released function, making a repository public or publishing a release.
- Don't delete files, data or commented-out code, even when nothing seems to use them: some of it is
  work I haven't published yet. A cleanup removes only code that has no effect. List the rest and
  let me decide.

## Packages, apps and sites

- I am the only author. Others are thanked in an `## Acknowledgments` section, the About tab of an
  app or the help page. In DESCRIPTION they get the role `ctb`, or `c("ctb", "cph")` for code that
  was adapted, never `aut`. They are not in the citation. Citing their papers in a references list
  is the right thing to do.
- Do not forget to mention data and code in the Acknowledgments and please check if we have the
  licence to publish data or code of others. I publish under GPL3. For code and data using MIT please tell me what to do.
- My projects are not publications: don't suggest DOIs, Zenodo, JOSS or other publishing extras.
  The CITATION.cff files stay as they are.
- Don't add LinkedIn to my sites or their markup.
- Sites and apps work on phones too.
- Rename functions outright: keep the old name as a deprecated alias only if other people use the
  package. At the time I think nobody uses my packages.
- Shiny apps follow the golem layout of golemworldbank: `app_ui.R`, `app_server.R`, `run_app.R`,
  one `mod_*.R` per tab, `fct_*.R` for logic and plots, and `utils_helpers.R`. Each app stays
  independent and keeps its own copy of the functions it shares with other apps.
- Shiny apps share one stylesheet, `sedzinfo.github.io/shiny/apps.css`, which each app loads with
  `shared_css()`; it is not copied into the apps. Its first section names the colors
  (`--sedz-bg-dark`, `--sedz-text-dark`, `--sedz-accent-dark`, `--sedz-accent-light` and the
  others). The stylesheets of the apps use these names, not new color codes, and a new color gets a
  name there first. In every app, links are dark orange in light mode (`--sedz-accent-light`) and
  yellow in dark mode (`--sedz-accent-dark`). In dark mode other colored text is yellow too, but
  colors that tell the series of a chart apart stay as they are. Buttons keep each app's own color.
- A package that marks its internal functions `@noRd` keeps doing so.
- READMEs install with pak: `pak::pak("sedzinfo/<repo>")` from GitHub, `pak::pak("url::<link>")`
  for the release tarball and `pak::local_install()` in a clone. The tarball link has the version
  in it, so a version bump updates the README in the same commit.
- The badges at the end of a README, in order: R-universe, Stars, Watchers, Repo Size, Open Issues,
  Forks, Last Commit, Contributors, License, Workflow Status, R-CMD-check.
- rwf has two READMEs, `README.md` and `rwf/README.md`: keep them the same.

## rwf

- I work on rwf's R code only in `rwf/working_functions`, and I copy the changes to `rwf/rwf/R`
  myself: `generate_package.R` copies the files and runs `document()`, which remakes `rwf/rwf/man`.
  Don't edit or copy files into `rwf/rwf/R` or `rwf/rwf/man`. To test a change, install a copy of
  the package outside the repository.
- Normally, work only in `rwf/working_functions`, and in `rwf/rwf/tests/testthat` for the tests.
  Change pwf and the copies of rwf in vignettes only when I ask.

## pwf

- pwf is the Python port of rwf, and rwf is the original. Use rwf's names exactly: functions,
  arguments and output columns. When the results differ, R is right.
- Fixing a misspelled name in rwf means fixing it in pwf too.
- Fixing something in rwf means fixing it in pwf too.

## shell_scripts

- Each script comes as a bash `.sh` and a PowerShell `.ps1` with the same arguments, output and exit
  codes, so it runs on Linux and Windows. Copy the patterns of the existing pairs.
- A `.ps1` file is plain ASCII and works in both Windows PowerShell 5.1 and PowerShell 7.
- Scripts that run once go in `setup/`, which is not on the PATH.
- Each script gets a row in the README's table and a section of its own.

## vignettes

- Plots fill the text width: `quarto/_shared/_figures.yml` makes them 7 in wide. In a chunk, change
  only `fig.height`. Hand-made ggplots use `base_size` 10 or more, text size 8 or more and
  `geom_text` size 2.8 or more.
- The front matter of a page has only `title`, `description` and `author`.
- A page sources `code_rwf.R` only when it calls rwf functions.
- Render the sites locally with `render.R` before I push, so CI doesn't have to run pages again.
