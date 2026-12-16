# Energy and Emissions Analysis: Colorado Outlook to 2030

An R Markdown analysis of Colorado's statewide greenhouse gas inventory emissions (CDPHE, 2005–2023). It covers sector and energy-category trends, statistical testing, and ARIMA forecasts to 2030 compared with the state's emission reduction targets.

**Author:** Joachim Vogl

**Course:** ESS 523A, Environmental Data Science, Fall 2026

## Report

- **[View the report online](https://github.com/jovogl/Energy-and-Emissions-Analysis-Colorado-Outlook-to-2030/blob/main/Final-Report_GHG2025.html)** (HTML)
- **`Final-Report_GHG2025.pdf`**: PDF version
- **`Final-Report_GHG2025.Rmd`**: the source code that produces both

## Questions

1. What share of Colorado's emissions, and of each greenhouse gas, comes from the energy sector?
2. How have emissions from each energy category (electric power, oil and gas, transportation, homes and businesses, industrial fuel use, coal mining) changed from 2005 to 2023?
3. Did oil and gas methane emissions differ before and after Colorado's 2014 Regulation 7 methane rules?
4. Where are emissions headed by 2030, and how does that compare with the state's 2025 and 2030 targets?

## Methods

- **Data cleaning and aggregation:** `dplyr` and `tidyr`
- **Visualization:** `ggplot2`
- **Energy-sector share:** energy emissions as a percent of the statewide total, overall and for each gas
- **Simple linear regression:** the trend for each energy category (slope, R², p-value), with residual diagnostics
- **Descriptive statistics:** mean, standard deviation, and coefficient of variation
- **Welch two-sample t-test:** oil and gas methane before vs. after 2014, with Shapiro-Wilk and Levene assumption checks
- **Pearson correlation:** residential vs. commercial natural gas emissions
- **ARIMA forecasting to 2030:** with 95% prediction intervals (`forecast::auto.arima`)
- **Linear trend projection:** used as a comparison forecast

## Key results

- Gross emissions fell from 140.3 Tg CO2e in 2005 to 118.4 Tg in 2023, a 15.6% decrease.
- The energy sector accounts for over 80% of gross emissions and fell 20% over the period.
- The largest decreases were in coal mining (−79%) and electric power (−33%). Oil and gas methane averaged 29% lower from 2014 to 2023 than from 2005 to 2013 (p < 0.001).
- Transportation was flat over the period. Homes and businesses rose 11%.
- The ARIMA forecast projects about 110 Tg in 2030 (95% range: 97–124 Tg). The state's 2030 target is about 70 Tg.

1 Tg = 1 million metric tons. CO2e uses 100-year global warming potentials (IPCC AR5).

## R packages

| Package | Used for |
|---|---|
| `tidyverse` | Core data workflow: `readr` (loading data), `dplyr` and `tidyr` (cleaning and reshaping), `ggplot2` (plots) |
| `rstatix` | t-test, Shapiro-Wilk, Levene, and correlation tests |
| `forecast` | ARIMA models and forecasts |
| `knitr` | Formatted tables (`kable`) |
| `rmarkdown` | Knitting the report |
| `tinytex` | LaTeX distribution for building the PDF |

## Reproducing the report

1. Clone this repository and open `Final-Report_GHG2025.Rmd` in RStudio.
2. Install the packages:
   ```r
   install.packages(c("tidyverse", "rstatix", "forecast", "knitr", "rmarkdown", "tinytex"))
   tinytex::install_tinytex()   # only needed if you don't already have LaTeX
   ```
3. Knit `Final-Report_GHG2025.Rmd` to PDF (built with XeLaTeX) or to HTML.

The PDF version uses the Cambria and Consolas fonts. If they aren't installed on your computer, change `mainfont` and `monofont` in the YAML header.

## Limitations

- The inventory is the state's estimate, built mostly from fuel and production data rather than direct measurement.
- The data contain 19 yearly values, so trends describe patterns over time, not causes.
- The forecasts assume past patterns continue and do not include future policy changes.
- See the Limitations section of the report for details.

## Repository structure

```
├── CDPHE_Data/
│   ├── Final_GHG_Data_25 (version 1).csv               # CDPHE 2025 inventory data
│   └── RDescription_CO_GHG_Inventory_Data_2025Dec.csv  # data description
├── Final-Report_GHG2025.Rmd    # report source
├── Final-Report_GHG2025.pdf    # PDF report
├── Final-Report_GHG2025.html   # HTML report (published with GitHub Pages)
├── .gitignore
└── README.md
```
