# Factors Associated with Infant Mortality Across Countries in 2022

## Online Statistical Report

[View the Full Statistical Analysis](https://mohaalrashdi-stats.github.io/infant-mortality-data-analysis/Project_1.html)

![Language](https://img.shields.io/badge/Language-R-276DC3)
![Report](https://img.shields.io/badge/Report-Quarto-4B80C6)
![Methods](https://img.shields.io/badge/Methods-Statistical%20Inference-168579)

**STAT5539 – Data Analysis | Project I | Sultan Qaboos University**  
Portfolio by Mohammed Ahmed Nasser Al Rashdi · Collaborative academic project

## Project overview

This project investigates how economic conditions and physician availability are associated with infant mortality across countries and economies in 2022. It combines exploratory data analysis (EDA) and statistical inference to examine differences across income groups and relationships between numerical indicators.

The objective is to understand patterns in country-level health outcomes, rather than establish causal effects or make individual-level predictions.

## Dataset

The prepared dataset combines two World Bank sources: the 2022 World Development Indicators and historical income classifications for calendar year 2022. The original indicators were reshaped from long to wide format and merged using three-letter country codes.

| Dataset summary | Value |
| --- | ---: |
| Year of observation | 2022 |
| Countries and economies | 217 |
| Variables | 12 |
| Duplicate country codes | 0 |
| Complete cases for RQ1 | 195 |
| Complete cases for RQ2 | 190 |
| Complete cases for RQ3 | 125 |

### Main variables

| Variable | Description |
| --- | --- |
| `infant_mort` | Infant deaths per 1,000 live births |
| `income` | World Bank income classification (four groups) |
| `gdp_pc` | GDP per capita |
| `physicians` | Physicians per 1,000 people |

## Research questions and methodology

| Research question | Statistical approach |
| --- | --- |
| RQ1: Does mean infant mortality differ across income groups? | Welch ANOVA, pairwise Welch t-tests with Holm adjustment, and Bonferroni-adjusted confidence intervals |
| RQ2: How is GDP per capita associated with infant mortality? | Spearman rank correlation |
| RQ3: How is physician density associated with infant mortality? | Spearman rank correlation |

The analysis also includes:

- Missing-value assessment, duplicate checks, and validation of numerical values.
- Question-specific complete-case analysis to retain available information without imputation.
- IQR-based detection and investigation of potential outliers.
- Descriptive statistics, histograms, boxplots and scatterplots with LOESS smoothing.
- Shapiro–Wilk and Fligner–Killeen tests to assess normality and equality of variances for RQ1.
- Sensitivity analyses excluding the highest infant mortality observation temporarily.

## Key findings

| Analysis | Reported result | Interpretation |
| --- | --- | --- |
| Income groups | Welch F = 56.222; p < 0.001 | Mean infant mortality differs significantly across income groups. |
| GDP per capita | Spearman rho = -0.854; p < 2.2e-16 | Higher GDP per capita is associated with lower infant mortality. |
| Physician density | Spearman rho = -0.837; p < 2.2e-16 | More physicians per 1,000 people are associated with lower infant mortality. |

Low-income countries had the highest observed mean infant mortality (51.99 deaths per 1,000 live births), while high-income countries had the lowest (5.21). All six pairwise income-group comparisons were statistically significant after Holm adjustment.

Sensitivity analyses supported the main conclusions. After removing the highest infant mortality observation, the GDP and physician correlations remained strongly negative (-0.852 and -0.833, respectively).

These are findings from the original project report. Associations do not establish causation.

## Full statistical report

The Quarto report contains the R code, statistical outputs, graphs, research hypotheses, interpretations and limitations.

- [View or download the HTML report](Project_1.html)
- [View the Quarto source code](Project_1.qmd)

For an online rendered report, enable GitHub Pages and open `Project_1.html` on the published site.

## Repository structure

Recommended filenames for the public portfolio:

```text
README.md
Project_1.qmd
Project_1.html
worldbank_2022.csv    # include only if redistribution is permitted
```

The supplied HTML originally uses a separate `Project_1_files/` directory for charts and styling. For the structure above, render a self-contained HTML report by adding `embed-resources: true` under `format: html:` in the Quarto YAML header. Alternatively, retain and upload the complete `Project_1_files/` directory alongside the HTML.

## Reproduce the analysis

1. Install R and Quarto (RStudio is recommended).
2. Obtain the prepared dataset from the project files or the original World Bank sources, subject to the applicable terms of use. Place the prepared CSV next to the Quarto file with the exact name `worldbank_2022.csv`.
3. Install the required R packages if necessary:

   ```r
   install.packages(c("dplyr", "ggplot2", "knitr", "rmarkdown"))
   ```

4. Open `Project_1.qmd` in RStudio and select **Render**, or run the following command from a terminal in the project directory:

   ```sh
   quarto render Project_1.qmd --to html
   ```

The analysis begins from the prepared CSV; the original World Bank downloads and separate preprocessing scripts are not included in the supplied project files.

## Limitations and responsible data use

- The data are observational and cross-sectional, covering only 2022; temporal trends and causal relationships cannot be established.
- Physician density has 92 missing observations (42.40%); missingness differs across income groups and may bias complete-case findings.
- Extreme observations may influence statistical estimates, although the reported sensitivity analyses supported the main findings.
- Normality and equal variance assumptions were not satisfied for RQ1. Welch ANOVA addresses unequal variances, but non-normality remains a limitation.
- The findings describe country-level associations and should not be interpreted as individual-level effects.

## Skills demonstrated

- Statistical inference and hypothesis testing
- Nonparametric correlation analysis and multiple comparisons
- Data cleaning and quality assessment
- Exploratory data analysis and visualization using ggplot2
- Sensitivity analysis and responsible statistical interpretation
- Reproducible reporting using R, RStudio and Quarto
- Collaborative research and communication of findings

## Data sources

- [World Bank – World Development Indicators](https://databank.worldbank.org/source/world-development-indicators)
- [World Bank – Country income classifications](https://datahelpdesk.worldbank.org/knowledgebase/articles/378834-how-does-the-world-bank-classify-countries)

## Contributions and acknowledgements

This was a three-member group project completed for STAT5539 at Sultan Qaboos University under Dr. Iman Al-Hasani. As documented in the original report, the group contributed equally to data preparation, exploratory analysis, statistical testing, interpretation and report writing. This portfolio showcases my participation in that collaborative work.

## Generative AI use

The original project declaration records the use of ChatGPT to support R programming, statistical understanding and report organization. The group performed the analyses in RStudio and reviewed the outputs and conclusions. ChatGPT also assisted in preparing this README from the original project materials. The portfolio owner should verify the README and final public files before publication.

