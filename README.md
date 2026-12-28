# Data Analysis with R

[![DOI](https://zenodo.org/badge/github/1515576471.svg)](https://doi.org/10.5281/zenodo.25729738)

**From your first spreadsheet to a published paper**

A free, self-paced Quarto book for master's students, PhD students and other researchers in biology and health who know the
basics of R. It has 12 sessions and 3 reference pages, and takes about 17 hours.

**Live site** https://sufyansuleman.github.io/R_analysis/

## Four Courses

| Course | Website | Repository |
| --- | --- | --- |
| 1. Getting Started with R | [Open](https://sufyansuleman.github.io/R_basic/) | R_basic |
| 2. Data Analysis with R | [Open](https://sufyansuleman.github.io/R_analysis/) | R_analysis |
| 3. Research with R | [Open](https://sufyansuleman.github.io/R_research/) | R_research |
| 4. Statistics with R | [Open](https://sufyansuleman.github.io/R_statistics/) | R_statistics |

## Content

| # | Session |
| --- | --- |
| 1 | [Organising Research Data](sessions/research-data.qmd) |
| 2 | [Reshaping and Joining Data](sessions/reshape-join.qmd) |
| 3 | [Dates, Text and Missing Values](sessions/dates-text-missing.qmd) |
| 4 | [Plots for Papers](sessions/paper-plots.qmd) |
| 5 | [Statistics 1, Design and Estimates](sessions/stats-design.qmd) |
| 6 | [Statistics 2, Choosing and Running Tests](sessions/stats-tests.qmd) |
| 7 | [Regression](sessions/regression.qmd) |
| 8 | [Repeated Measurements](sessions/repeated-measurements.qmd) |
| 9 | [Many Variables at Once](sessions/many-variables.qmd) |
| 10 | [Functions and Repeated Work](sessions/functions-loops.qmd) |
| 11 | [Reproducible Research](sessions/reproducible.qmd) |
| 12 | [Final Project](sessions/final-project.qmd) |

The reference pages are [Which Test Should I Use?](reference/which-test.qmd), [Cheat Sheet](reference/cheat-sheet.qmd) and
[Write Up Your Results](reference/writing-results.qmd).

## Running the Book Locally

1. Clone this repository and open `R_analysis.Rproj` in RStudio.
2. Install the required packages.

   ```r
   install.packages(c(
     "here", "tidyverse", "usethis", "webexercises", "knitr",
     "rmarkdown", "readxl", "janitor", "patchwork", "broom",
     "lmerTest", "broom.mixed", "pheatmap"
   ))
   ```

3. Install [Quarto](https://quarto.org/docs/get-started/), then run `quarto preview` for a live preview or `quarto render`
   to build the site in `_book/`.

## Project Structure

| Path | Description |
| --- | --- |
| `sessions/` | The course sessions |
| `reference/` | Test guide, cheat sheet and help with writing up results |
| `programme/` | Start page and roadmap |
| `appendix/` | Glossary, troubleshooting, references, acknowledgements |
| `data/` | Datasets used in the course |
| `R/` | Helper scripts |
| `includes/` | Shared assets |

## License

This work is licensed under a
[Creative Commons Attribution 4.0 International License](LICENSE.md)
(CC BY 4.0).

## Authors

- **Sufyan Suleman** - Department of Biomedicine, Faculty of Health,
  Aarhus University, Denmark
- **Asmat Ullah** - Department of Biomedicine, Faculty of Health,
  Aarhus University, Denmark

## Citation

> Suleman, S., & Ullah, A. (2026). *Data Analysis with R: From your first spreadsheet to a published paper*. Zenodo.
> <https://doi.org/10.5281/zenodo.25729738>

```bibtex
@misc{suleman_data_analysis_with_r,
  author = {Suleman, Sufyan and Ullah, Asmat},
  title  = {Data Analysis with R: From your first spreadsheet to a published paper},
  year   = {2026},
  publisher = {Zenodo},
  doi    = {10.5281/zenodo.25729738},
  url    = {https://doi.org/10.5281/zenodo.25729738}
}
```
