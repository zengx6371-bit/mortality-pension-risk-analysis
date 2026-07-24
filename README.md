# Mortality Modeling and Pension Risk Transfer Analysis

## 1. Project Overview

This project builds a mortality modeling and pension valuation workflow to evaluate how gender-specific mortality assumptions can affect pension present value estimates and risk transfer analysis.

## 2. Business / Risk Question

- How do mortality rates vary by age and gender?
- How does using a gender-specific mortality model change pension present value estimates?
- What are the implications for longevity risk, pension liabilities, and risk transfer decisions?

## 3. Dataset

The original project used pension participant and exposure data. To avoid privacy and data sensitivity issues, raw data is not included in this repository. The repository includes the analysis file and final report only.

## 4. Methodology

- Cleaned exposure and pension participant data
- Built age-gender mortality tables from exposure and death counts
- Estimated mortality rates using Poisson and quasi-Poisson models
- Compared gender-specific and total-population mortality assumptions
- Calculated annuity present values under alternative mortality models
- Summarized valuation differences by gender and total portfolio

## 5. Key Findings

1. Mortality assumptions can materially affect pension valuation.
2. Gender-specific modeling provides more detailed risk segmentation than a total-population model.
3. Present value differences help quantify the financial impact of mortality model choice.

## 6. Business / Risk Implications

The project shows how predictive analytics and actuarial-style modeling can support pension risk transfer, liability valuation, longevity risk analysis, and insurance risk decision-making.

## 7. Tools

R, dplyr, ggplot2, readxl, Poisson regression, quasi-Poisson regression, present value modeling, mortality-rate analysis.

## 8. Repository Structure

- `notebooks/`: R Markdown analysis file
- `reports/`: final rendered report
- `figures/`: selected charts, if added later
- `data_sample/`: anonymized sample data, if added later
- `src/`: reusable scripts, if added later
