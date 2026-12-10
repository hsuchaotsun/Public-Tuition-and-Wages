# Public College Tuition and Local Wages, 2020–21 to 2025–26

## Overview

This project compares published tuition and fees at U.S. public colleges with local wages in all 50 states and Washington, DC, from 2020–21 to 2025–26.

The goal is to show where tuition takes up a larger share of local pay, so state higher education agencies know where to review tuition and financial aid first.

**Interactive website:** [ba777-a03-website.vercel.app](https://ba777-a03-website.vercel.app/?state=MA)
**Tableau dashboard:** [Public College Tuition and Local Wages](https://public.tableau.com/app/profile/fang.han.chang/viz/A03-Public-Tuition-and-Wages/PublicCollegeTuitionandLocalWages?publish=yes)

## Business Problem

State higher education agencies need to decide where to review tuition and financial aid first. Tuition takes a different share of local pay in each state. Comparing published prices, wage growth, and the gap between public two-year and four-year options shows which states should be reviewed more closely.

## Project Objectives

- Compare tuition trends at public two-year and four-year colleges
- Find states where four-year tuition grew faster than local wages
- Compare how much tuition growth and wage growth vary from year to year
- Measure how widely published prices vary across states
- Rank states by tuition as a share of local median pay
- Estimate how much a family could save by starting at a two-year college
- Test whether a 450-hour part-time job could cover a year of tuition

## Data Sources

- College Board, *Trends in College Pricing 2026*, Table CP-5: Public two-year in-district and four-year in-state tuition and fees by state
- U.S. Bureau of Labor Statistics, Occupational Employment and Wage Statistics (OEWS), May state estimates, 2020–2025: Annual mean, annual median, and mean hourly wages for all occupations

## Tools and Technologies

Google BigQuery (SQL), Google Colab, Jupyter Notebook, DuckDB (result verification), Tableau, HTML/CSS/JavaScript (website), Vercel

## Methodology

1. Load six OEWS wage files (223,927 rows) and four College Board tuition tables into BigQuery.
2. Clean the wage data one year at a time. Keep state-level All Occupations records and convert wage fields to numbers.
3. Reshape the tuition data from year columns into rows, clean the dollar amounts, and keep 2020–21 through 2025–26.
4. Match each academic year to the May wage estimate from its starting year (for example, 2025–26 tuition with May 2025 wages).
5. Check data quality: missing values, duplicates, zero or negative values, and coverage by year.
6. Answer seven research questions in BigQuery SQL, and check selected results independently.

## Key Findings

- From 2020–21 to 2025–26, average published tuition and fees rose 12.6% at two-year colleges and 13.7% at four-year colleges.
- Four-year tuition grew faster than local wages in 5 of 51 places: Missouri, Wyoming, Connecticut, New Jersey, and Minnesota. Missouri had the largest gap, at 16.90 percentage points.
- In 2025–26, one year of four-year tuition equaled 7.8% of local annual mean wages in DC and 26.2% in Vermont.
- Measured against median pay, Pennsylvania had the highest four-year tuition-to-pay ratio, at 34.19%.
- Starting at a two-year college saved between USD 1,780 (South Dakota) and USD 12,135 (Connecticut) in first-year published tuition.
- A 450-hour part-time job at the local mean wage covered two-year tuition in all 49 states with data, and four-year tuition in 39 of 51 places.

## Repository Structure

- `A03-Public-Tuition-and-Wages.ipynb`: Data cleaning, data quality checks, SQL analysis, findings, and references
- `README.md`: Project overview

## How to Use

Open the notebook on GitHub to read the analysis and the saved results. To run it again, open it in Google Colab and sign in with a Google account that can run BigQuery jobs in project `ba-777-g3` and read dataset `a03_tuition_wages`. Then select **Runtime → Restart and run all**.

## Limitations

The analysis uses published tuition before financial aid, so it does not show what students actually pay. Growth rates are nominal and not adjusted for inflation. Two-year tuition is missing for Alaska and DC. Year-to-year changes are based on only five observations, and 2020–21 falls during the COVID-19 pandemic. A separate review of net prices, financial aid, and living costs would be needed to measure affordability for individual students.

## Project Context

This project was developed for BA 777 (Cohort A, Team A03), a graduate-level business analytics course.

**Team members:** Ateh Nji-Tanji, Chao Tsun Hsu (Sonic), Fang Han Chang (Peter), Jingjia Hao (Sally)

The College Board workbook does not have an open license. It is cited here and shared only in the course project folder. Contributions, data sources, and results should be documented accurately and in line with course and team-sharing requirements.
