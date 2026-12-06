# My writing style

How I write code and text in my repositories: R packages, Shiny apps and Quarto sites. Follow it in
everything new you write. Leave existing code and text that you aren't asked to change as it is:
don't reformat it.

## R code

Compact, as in rwf:

- No spaces around `<-`, `=`, `==` and the other operators, or after commas.
- `if(` without a space, `for (` with one, a space before `{`, and `} else {`.
- Double quotes, `TRUE` and `FALSE` in full, and an explicit `return()` at the end of a function.
- Two spaces of indentation. A long call breaks after a comma, with the next lines aligned under its
  first argument. In ggplot2, `+` ends the line and the next layer is indented two spaces.

```r
report_correlation<-function(x,y=NULL,method="pearson",alpha=.05,file=NULL) {
  Var1<-Var2<-value<-NULL
  result<-psych::corr.test(x,y,method=method,alpha=alpha)
  if(length(result$n)==1) {
    names(result$n)<-"n"
  } else {
    result$n<-data.frame(result$n)
  }
  for (i in seq_len(ncol(x))) {
    x[,i]<-as.numeric(x[,i])
  }
  plot<-ggplot(df,aes(x=Var1,y=Var2,fill=value))+
    geom_tile(color="white")+
    theme_bw(base_size=base_size)
  return(list(result=result,plot=plot))
}
```

- Function names start with a verb, in snake_case: `compute_`, `plot_`, `report_`, `generate_`,
  `get_`. Charts are `plot_`, not `draw_`.
- Functions of other packages are called as `pkg::fun()` and listed in `@importFrom`. Column names
  that ggplot2 uses are set to `NULL` at the top, as `Var1<-Var2<-value<-NULL` above.
- Several results come back as a named list.
- Sections of a file start with a banner of 90 `#`:

```r
##########################################################################################
# CORRELATION MATRIX
##########################################################################################
```

- Keep commented-out code and notes: cleanups don't delete them.

## Help pages (roxygen)

Every function, internal ones too, has full roxygen: `@title`, `@description`, `@param` for each
argument, `@return`, `@examples` that run, and `@export` or `@keywords internal`. Each line is short
and plain:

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
#' report_correlation(x=mtcars[,1:3])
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
`myfunction(argument_1="something",argument2="something_else")`
not
`myfunction("something","something_else")`

## Repositories

- The `.gitignore` of every repository lists `.RData` and `.Rhistory`, so R session files are never
  committed. A new repository gets both lines too.
