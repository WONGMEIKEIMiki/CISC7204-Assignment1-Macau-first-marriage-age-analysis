# Is the Age of First Marriage in Macau Delayed?

<p align="center">
  <strong>A data science and data visualization study of first-marriage trends in Macau from 2010 to 2025</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter Notebook">
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Status-Completed-2EA44F" alt="Completed">
</p>

<p align="center">
  <strong>
    <a href="./notebooks/Macau_Marriages.ipynb">View Notebook</a>
    ·
    <a href="./CISC7204-Assgn01-MC64212-PreliminaryProjectProposal.pdf">Read Project Proposal</a>
    ·
    <a href="#visualizations">View Visualizations</a>
  </strong>
</p>

---

## Project Overview

This project investigates whether the age of first marriage in Macau was delayed between 2010 and 2025. It combines official statistics on median age at first marriage with first-marriage registration counts by year, spouse category, and age group.

The analysis was completed in Python using Pandas, Matplotlib, and Seaborn. The workflow includes data preparation, exploratory data analysis, and three visualizations that present long-term changes in first-marriage patterns.

### Research Question

> **Is the age of first marriage in Macau delayed?**

### Key Findings

- The median age at first marriage increased from **26.0 to 30.0 years for females** and from **28.1 to 31.5 years for males** between 2010 and 2025.
- Males consistently recorded a higher median age at first marriage than females.
- The **25–34** age group remained the largest first-marriage group for both brides and grooms.
- First-marriage registrations among people aged **under 25** generally decreased, while older age groups became more prominent.
- Overall, the results indicate that first marriage in Macau shifted toward older ages during the study period.

---

## Visualizations

### Figure 1. Median Age at First Marriage in Macau

![Median age at first marriage in Macau from 2010 to 2025](figures/fig1_median_age_first_marriage.png)

The line chart compares annual median first-marriage ages for females and males. Although there are short-term fluctuations, both series show a clear long-term increase.

**Main insight:** The upward trend supports the conclusion that first marriage in Macau was delayed between 2010 and 2025.

### Figure 2. Female (Bride) First-Marriage Registrations by Age Group

![Female bride first-marriage registration heatmap by year and age group](figures/fig2_bride_first_marriage_heatmap.png)

The red heatmap shows first-marriage registration counts for brides across four age groups. Darker cells represent higher registration counts.

**Main insight:** The 25–34 group remained dominant, registrations under age 25 declined, and older age groups became more visible over time.

### Figure 3. Male (Groom) First-Marriage Registrations by Age Group

![Male groom first-marriage registration heatmap by year and age group](figures/fig3_groom_first_marriage_heatmap.png)

The blue heatmap shows first-marriage registration counts for grooms across four age groups. Darker cells represent higher registration counts.

**Main insight:** The 25–34 group remained the largest group, while first marriages among people aged 35–44 also represented a noticeable share.

---

## Data and Methodology

The project uses two processed datasets covering 2010–2025:

| File | Description |
|---|---|
| `data/Median.xlsx` | Annual median age at first marriage for females and males |
| `data/Macau_Marriages.xlsx` | Marriage registrations by year, marriage type, spouse category, age group, and count |

The analysis followed these main steps:

1. Imported the two Excel datasets into Pandas DataFrames.
2. Filtered the marriage records to retain first-marriage observations.
3. Removed total rows to avoid double counting in the heatmaps.
4. Ordered the age groups as `<25`, `25–34`, `35–44`, and `>=45`.
5. Grouped registration counts by year and age group for brides and grooms separately.
6. Generated one line chart and two heatmaps using Matplotlib and Seaborn.
7. Interpreted the visual patterns to answer the research question.

The complete data preparation, analysis, and visualization workflow is available in the [Jupyter Notebook](./notebooks/Macau_Marriages.ipynb).

---

## Conclusion

The combined evidence indicates that first marriage in Macau shifted toward older ages between 2010 and 2025. Median first-marriage ages increased for both females and males, registrations among people under 25 declined, and older age groups became more prominent. The 25–34 age group nevertheless remained the main first-marriage group throughout the period.

---

## Project Team

This project was completed as a two-person group assignment by:

- Zhu Kerui
- Wong Mei Kei

---

## Repository Structure

```text
macau-first-marriage-age-analysis/
├── data/
│   ├── Macau_Marriages.xlsx
│   └── Median.xlsx
├── figures/
│   ├── fig1_median_age_first_marriage.png
│   ├── fig2_bride_first_marriage_heatmap.png
│   └── fig3_groom_first_marriage_heatmap.png
├── notebooks/
│   └── Macau_Marriages.ipynb
├── CISC7204-Assgn01-MC64212-PreliminaryProjectProposal.pdf
├── README.md
├── requirements.txt
```

---

## Project Files

- [Analysis Notebook](./notebooks/Macau_Marriages.ipynb)
- [Preliminary Project Proposal](./CISC7204-Assgn01-MC64212-PreliminaryProjectProposal.pdf)
- [Marriage Registration Dataset](./data/Macau_Marriages.xlsx)
- [Median First-Marriage Age Dataset](./data/Median.xlsx)
- [Figure 1](./figures/fig1_median_age_first_marriage.png)
- [Figure 2](./figures/fig2_bride_first_marriage_heatmap.png)
- [Figure 3](./figures/fig3_groom_first_marriage_heatmap.png)

---

## Reproducing the Analysis

### Requirements

- Python 3.10 or later
- Jupyter Notebook

Install the required packages:

```bash
pip install -r requirements.txt
```

### Included Data

The analysis uses the following processed datasets:

- `data/Macau_Marriages.xlsx`
- `data/Median.xlsx`

### Running the Analysis

1. Download or clone this repository.
2. Open Jupyter Notebook.
3. Open `notebooks/Macau_Marriages.ipynb`.
4. Run all cells from top to bottom.
5. Confirm that the three project visualizations are generated in the `figures/` folder.

Expected outputs include:

- `figures/fig1_median_age_first_marriage.png`
- `figures/fig2_bride_first_marriage_heatmap.png`
- `figures/fig3_groom_first_marriage_heatmap.png`

---

## Data Sources

This project uses official public data from the following sources:

1. **Macau Women's Statistical Database — Median Age at First Marriage**  
   Provides annual median age at first marriage for females and males in Macau.  
   [View official data](https://www.womendb.ias.gov.mo/www/ratio/search?ratioId=e477e16dbc104575ac5eb3e594af657a&lgType=tx-mo)

2. **Statistics and Census Service of the Macao SAR Government — Demographic Statistics**  
   Provides annual marriage registration data by marriage type, spouse category, and age group.  
   [View official data](https://www.dsec.gov.mo/zh-MO/Statistic?id=101)

---

### Data Usage and Permissions

This project uses publicly accessible official statistics published by the Macau Women's Statistical Database and the Statistics and Census Service of the Macao SAR Government.

The original data providers retain ownership of the published statistics. The data are used in this repository for educational analysis and visualization. Users should consult the official source websites for current attribution, reproduction, and reuse conditions before reusing or redistributing the data.

The processed Excel files were created for the submitted course analysis and are not presented as independently collected primary data.

---

<p align="center">
  CISC7204 Data Science and Data Visualization
</p>
