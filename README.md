# Remaining Federal Funding and Restoration of Disrupted NIH Grants

**Author:** Yoseph Feleke  
**Course:** MATH 261A, San Jose State University  
**Date:** December 2026

## Overview

This project examines the association between remaining federal funding and restoration among 5,722 disrupted NIH award records using logistic regression, inverse hyperbolic sine transformations, natural cubic splines, and award-level cluster-robust inference.

Remaining funding exhibits a significant, positive, and nonlinear association with restoration after adjustment for institute, activity code, and disruption cohort. The primary model achieves an out-of-fold AUC of 0.868 under five-fold award-grouped cross-validation.

## Repository Structure

- `analysis/`: R Markdown notebook containing the complete analytical workflow.
- `data/`: Original NIH grant disruption dataset.
- `paper/`: Quarto report, rendered PDF, bibliography, and generated figures.

The final report is available in [261FinalProject.pdf](paper/261FinalProject.pdf).

## Data

Data were obtained from Grant Witness's [Federal Grant Terminations under the Trump Administration, 2025–Present](https://doi.org/10.5281/zenodo.24285437), version 2026-11-16.

The dataset is distributed under the [CC0 1.0 Universal license](https://creativecommons.org/publicdomain/zero/1.0/). The original NIH dataset is included in `data/nih_disruptions.csv`.

Additional documentation is available in the [NIH and AHRQ Grant Disruption Methodology](https://grantwitness.org/nih/updates/methodology).

## Reproducibility

The analysis was conducted using R 4.5.2 and Quarto 1.10.18.

| R package | Version |
|---|---|
| tidyverse | 2.0.0 |
| ggplot2 | 4.0.3 |
| dplyr | 1.2.1 |
| lubridate | 1.9.5 |
| scales | 1.4.0 |
| sandwich | 3.1.3 |
| lmtest | 0.9.40 |
| car | 3.1.5 |
| pROC | 1.19.1 |
| knitr | 1.52 |
| rmarkdown | 2.32 |
| quarto | 1.5.1 |

Install the required R packages and Quarto, together with a LaTeX distribution for PDF rendering.

To reproduce the project:

1. Clone or download the repository.
2. Open `261FINALPROJECT.Rproj` in RStudio.
3. Knit `analysis/261FinalProject.Rmd` to reproduce the analysis and regenerate the figures.
4. Render `paper/261FinalProject.qmd` to generate the final PDF report.

Relative file paths are used throughout. Cross-validation uses random seed 42.

## External Resources

Statistical literature, software documentation, and data documentation used in this project are cited in the final report.

OpenAI's ChatGPT was used to generate R code, which was reviewed and incorporated into the analysis, and to generate draft text, which was subsequently edited and rewritten for the final report. All analyses were executed locally, and reported numerical results were verified against the R output.

## Acknowledgments

This repository follows the [MATH 261A project template](https://github.com/peteragao/MATH261A-project-template), which is based on the template provided by [Rohan Alexander](https://github.com/RohanAlexander/starter_folder/tree/main).

Acknowledgment is also extended to Grant Witness for collecting, maintaining, and publicly distributing the grant disruption data.