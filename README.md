# Habits and Health: What U.S. Counties Tell Us

**MATH 014 – Introduction to Data Science | Howard University | Fall 2026**

## Project overview

This project investigates how health risk behaviors relate to health outcomes across U.S. counties. I focused on three health behaviors — physical inactivity, smoking, and binge drinking — and their relationships with eight health outcomes.

## Dataset

- **Source:** [CDC PLACES: Local Data for Better Health – County Data, 2025 Release](https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-County-Data-20/swc5-untb/about_data)
- **Original dataset:** 229,298 records and 22 columns.
- **Cleaned dataset:** 2,956 counties and 14 columns.
- **Observation year:** 2023.

## Data cleaning and preparation

- Checked for missing values and duplicate records.
- Filtered for 2023 age-adjusted prevalence estimates.
- Selected three health behaviors and eight health outcomes.
- Removed unavailable prevalence estimates.
- Restructured the dataset to contain one row per county.

The cleaned dataset contains no missing values or duplicate county identifiers.

## Key findings

- Smoking and COPD showed the strongest positive behavior–outcome correlation (r = 0.941).
- Physical inactivity was strongly associated with diabetes (r = 0.873).
- Average diabetes prevalence increased from 8.99% to 13.97% between the lowest and highest physical inactivity groups.
- Binge drinking showed an unexpected negative correlation with diabetes (r = −0.651).

These findings represent county-level associations and do not establish causation.

## Tools and libraries

- Python
- Pandas
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

## Repository contents

- Jupyter notebook containing the complete analysis
- Cleaned CSV dataset
- Exported HTML notebook
- Final project report
- Presentation slides

## Important note on interactive visualizations

The interactive Plotly visualizations are not visible directly on GitHub due to large output files and rendering limitations. The exported HTML file also encounters a rendering error when viewed online.

For the full interactive experience, download the Jupyter notebook and run it locally using Jupyter Notebook or VS Code with the required Python libraries installed.

## Limitations

The analysis uses county-level estimates from a single observation year. Socioeconomic conditions, healthcare access, and other unexamined factors may influence the observed relationships.

## Acknowledgments

The dataset was provided by the Centers for Disease Control and Prevention (CDC). ChatGPT was used to assist with code organization, visualization development, and project preparation.
