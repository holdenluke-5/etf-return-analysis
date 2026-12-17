# Do U.S. ETFs Pay Off, and Does the Type Matter?

A statistical analysis of one-year returns for 1,491 U.S. exchange-traded funds (ETFs), built in Excel for INFO 1020 Analytics II at the University of Denver, Daniels College of Business (Fall 2026).

**Author:** Luke Holden ([LinkedIn](https://www.linkedin.com/in/lukerholden))

## The question

Is buying a U.S. ETF a reasonable bet for a first-time investor, like a college student? And which types of ETF should they favor or avoid?

## Data

- **Source:** Leone, S. (2021). *US funds dataset from Yahoo Finance* [Data set]. Kaggle. https://www.kaggle.com/stefanoleone992/mutual-funds-and-etfs
- **One row:** one U.S. ETF, with its one-year return over the 12 months ending June–August 2021
- **Cleaning:** Started with 2,310 ETFs and 142 columns. Removed 819 ETFs missing a category or a one-year return, kept 7 columns, and grouped fund categories into 4 asset groups (Stock, Bond, Leveraged/Inverse, Other). No duplicates were found. 9 extreme returns were kept because they are real leveraged and inverse products.
- **Final dataset:** 1,491 ETFs (`data/etf_returns_cleaned.csv`)

## Methods

| Analysis | What I did |
|---|---|
| Descriptive picture | Mean, median, spread and share of ETFs with a positive return |
| 95% confidence interval | t interval for the mean one-year return |
| One-sample t-test | H0: mean return = 0 vs. H1: mean return > 0 (α = .05) |
| One-way ANOVA | One-year return by asset group, with Tukey HSD follow-up and a sensitivity check |
| Chi-square test of independence | Asset group vs. whether the one-year return was positive |

All work is in Excel. The final deliverable was a recorded presentation and slide deck.

## Key findings

- **ETFs paid off on average.** The mean one-year return was 35.86% (median 36.36%), and 91% of ETFs had a positive year.
- **The true average is about a third.** 95% confidence interval: 33.52% to 38.19%.
- **The average is clearly above zero.** t = 30.14, df = 1,490, p < .001.
- **Asset group matters for returns.** ANOVA F = 59.73, p < .001. Stock ETFs averaged 45.31%, Leveraged/Inverse 33.28%, Other 28.22% and Bond 5.09%. Tukey HSD found every pair different except Other vs. Leveraged/Inverse. Asset group explains about 11% of the variation in returns.
- **Asset group is linked to whether a fund made money.** χ² = 477.71, df = 3, p < .001, Cramér's V = .57. The share of ETFs with a positive return was .99 for Stock, .98 for Other, .85 for Bond and only .48 for Leveraged/Inverse.

**Recommendation for a first-time investor:** build around stock ETFs and skip leveraged and inverse funds. The probability that none of 10 stock ETFs lost money was .94, compared with .38 for 10 ETFs picked at random.

## Limitations

- **One 12-month window.** Returns end June–August 2021, a strong stretch for stocks, so they don't predict future returns.
- **819 funds removed.** Dropping ETFs with missing data could bias the sample.
- **Unequal spread across groups.** The ANOVA equal-spread check failed (largest SD ÷ smallest SD = 16.88), driven by Leveraged/Inverse funds. Re-running the ANOVA without that group gave the same conclusion (F = 449.47, p < .001).
- **No fees or risk path.** The analysis ignores expense ratios and how far a fund fell during the year.

## Files

| File | Contents |
|---|---|
| `data/etf_returns_cleaned.csv` | Cleaned dataset (1,491 ETFs, 7 variables) |
| `excel/ETF_Project_Workbook_view.pdf` | Every analysis tab of the workbook, viewable in the browser |
| `excel/ETF_Project_Workbook.xlsx` | Full workbook: data audit, descriptive stats, confidence interval, t-test, ANOVA, chi-square and presentation numbers (download to open in Excel) |
| `presentation/Do_US_ETFs_Pay_Off.pdf` | Final slide deck (PDF) |
| `presentation/Do_US_ETFs_Pay_Off.pptx` | Final slide deck (PowerPoint) |
