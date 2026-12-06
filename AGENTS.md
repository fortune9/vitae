# Repository Guidelines

## Project Structure

`vitae` is an R package for building CVs with R Markdown. Package code lives in `R/`, including entry constructors and output formats. Each directory under `inst/rmarkdown/templates/` contains a `template.yaml` descriptor, a starter CV in `skeleton/skeleton.Rmd`, and any supporting assets in `skeleton/` or `resources/`. Shared bibliography assets live in `inst/`. Tests live in `tests/testthat/`, user guides in `vignettes/`, generated help in `man/`, and data preparation scripts in `data-raw/`.

## Build, Test, and Render

Run these commands from the repository root with the package dependencies from `DESCRIPTION` installed.

- `R CMD build .` builds the source package.
- `Rscript -e 'devtools::check()'` runs package checks, including tests.
- `Rscript -e 'devtools::test()'` runs the testthat suite.
- `Rscript -e 'devtools::document()'` regenerates help pages and `NAMESPACE` after roxygen changes.

Rendering requires Pandoc 2.7 or newer. PDF templates also need a LaTeX installation with XeLaTeX.

## Coding Style and Documentation

Follow tidyverse style for new R code. Use two-space indentation and snake_case for functions and variables. Use `styler` on changed code if helpful and keep unrelated formatting out of the diff. Edit Markdown-enabled roxygen2 comments in `R/` and regenerate the corresponding files in `man/`.

## Testing

Put entry behavior tests in `tests/testthat/test-entries.R` and template rendering tests in `tests/testthat/test-template.R`. Name new test files `test-<feature>.R` and use descriptive `test_that()` labels. Run template tests locally with `Rscript -e 'devtools::test(filter = "template")'` when changing templates. These tests skip CI and CRAN and write rendered files to `tests/testthat/rendered/`.

## Commits and Pull Requests

Use short, descriptive commit subjects, as in `make the table cells aligned to top`. Create a branch for each PR, describe the change and how it was verified, and link the relevant issue. Open an issue and get maintainer agreement before substantial changes. Include a minimal reproducible example for bugs. Add a bullet under the current development heading in `NEWS.md` for user-facing changes, with your GitHub username and relevant issue or PR links.
