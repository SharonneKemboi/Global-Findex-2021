![Adults who could raise emergency funds, by account ownership band](repo_social_preview.png)

# Account Ownership and Financial Resilience: Global Findex 2021

Group project for *Insights through Data* (University of Edinburgh, 2026).

## Question
Is account ownership associated with financial resilience across countries, and do the
gender and income gaps in account ownership add anything once human development (HDI)
is accounted for?

Financial resilience is the share of adults who could raise emergency funds within
30 days *without any difficulty* (a stricter measure than the one the World Bank uses).

## Data
- World Bank Global Findex 2021 (country level, 123 economies; 120 in the models)
- UNDP Human Development Index
- Data files are not included in this repository. Download them from the
  [World Bank Global Findex](https://www.worldbank.org/en/publication/globalfindex)
  and [UNDP](https://hdr.undp.org/) sites.

## Method
- Cleaned 1,000+ columns down to 14, removed 22 regional aggregates, and built a gender gap
  and an income gap in account ownership
- Four nested linear regression models (R² 0.55 to 0.80), with standardised coefficients and
  drop-one R² to compare predictors
- Diagnostics: residual plots, Durbin–Watson, Cook's distance, VIF
- Robustness checks: income group in place of HDI, a looser resilience definition,
  removing the gender gap
- Decision tree and random forest classifiers, with 5-fold cross-validation, as a
  check that does not assume straight lines

## Key findings
- Account ownership alone explains 55% of the variation in resilience, but much of that
  reflects development: the link is weak within income groups (r = 0.04 in lower-middle income)
- With HDI and saving included, adjusted R² is 0.79; HDI and saving matter most
- The income gap is negatively associated with resilience (p = 0.001), but this does not hold
  under the looser definition, so it is treated as suggestive
- The gender gap adds nothing detectable (p = 0.63)
- Resilience rises sharply only above about 90% account ownership (54% on average, against
  17% to 28% in every lower band)

## Limitations
One year (2021, during COVID-19); observational country averages, not individuals;
self-reported resilience; access measured, not usage. Results show associations,
not causes.

## Repository contents
- `notebook.ipynb`: full analysis (Python, pandas, statsmodels, scikit-learn)
- `report.pdf`: written report
- `repo_social_preview.png`: image used above and for the GitHub link preview

## Run it
```
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn
```
Place the data files in `data/` and run the notebook top to bottom.

## Authors
Group project; see the report for contributors.
