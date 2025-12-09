# Statistical Analysis of Work Absenteeism

## Overview
This laboratory project involves a statistical analysis of an "Absenteeism at work" dataset. The goal is to apply data manipulation and visualization techniques to uncover patterns in employee absence records. The project also demonstrates the workflow of creating reproducible analysis reports using RMarkdown.

## Objectives
- **Reproducible Research**: Generating PDF reports from RMarkdown (`.Rmd`) files using LaTeX.
- **Data Wrangling**: Cleaning and preparing CSV data for analysis.
- **Exploratory Data Analysis (EDA)**: Using Base R plotting functions to visualize key variables.

## Analysis Tasks
The analysis focuses on the following relationships within the `Absenteeism_at_work.csv` dataset:
1.  **Height vs. Weight**: Scatter plot analysis to check for correlation between physical characteristics.
2.  **Absence Hours Distribution**: Histogram of total hours absent to understand the frequency of short vs. long absences.
3.  **Age Distribution**: Histogram showing the age demographic of absent employees.
4.  **Monthly Trends**: Bar plot of total absence hours aggregated by month (using `tapply`) to identify seasonal patterns.
5.  **Social Smoker Impact**: Box plots comparing absence hours between smokers and non-smokers.
6.  **Social Drinker Impact**: Box plots comparing absence hours between social drinkers and non-drinkers.

## Technologies
- **R Programming**: Base plotting (`plot`, `hist`, `barplot`, `boxplot`).
- **RMarkdown**: For literate programming and report generation.
- **LaTeX**: For typesetting the final PDF output.

## Files
- `Lab_report_YashMittal.Rmd`: The source code for the analysis and report.
- `Lab_report_YashMittal.pdf`: The compiled analysis report.
- `Absenteeism_at_work.csv`: The dataset used for analysis (Source: UCI Machine Learning Repository).
