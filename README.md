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
  <a href="./notebooks/Macau_Marriages.ipynb"><strong>View Notebook</strong></a> ·
  <a href="./CISC7204-Assgn01-MC64212-PreliminaryProjectProposal.pdf"><strong>Read Project Proposal</strong></a> ·
  <a href="#visualisations"><strong>View Visualisations</strong></a>
</p>

---

## Project at a Glance

This project investigates whether the age of first marriage in Macau was delayed between 2010 and 2025. Using official demographic statistics, the analysis combines median first-marriage age data with first-marriage registration counts by year, spouse category, and age group.

The project follows a practical data science workflow: data collection, restructuring, integration, exploratory data analysis, visualisation, and evidence-based interpretation.

### Research Question

> **Is the age of first marriage in Macau delayed?**

### Key Findings

- The median age at first marriage increased from **26.0 to 30.0 years for females** and from **28.1 to 31.5 years for males** between 2010 and 2025.
- Males consistently recorded a higher median age at first marriage than females.
- The **25–34** age group remained the largest first-marriage cohort for both brides and grooms.
- First-marriage registrations among people aged **under 25** generally decreased, while the **35–44** and **45 or above** groups became more prominent.
- Total first-marriage registrations fell moderately from approximately **5,500 in 2010** to approximately **4,700 in 2025**.

---

## Visualisations

### Figure 1. Median Age at First Marriage in Macau

![Median age at first marriage in Macau from 2010 to 2025](figures/fig1_median_age_first_marriage.png)

The line chart compares annual median first-marriage ages for females and males. Despite several short-term fluctuations, both series show a clear long-term increase.

**Main insight:** The upward trend supports the conclusion that first marriage in Macau was delayed between 2010 and 2025.

### Figure 2. Female (Bride) First-Marriage Registrations by Age Group

![Female bride first-marriage count heatmap by year and age group](figures/fig2_bride_first_marriage_heatmap.png)

The red heatmap shows first-marriage registration counts for brides across four age groups. Darker cells represent higher registration counts.

**Main insight:** The 25–34 group remained dominant, registrations under age 25 declined substantially, and registrations in older age groups became more visible over time.

### Figure 3. Male (Groom) First-Marriage Registrations by Age Group

![Male groom first-marriage count heatmap by year and age group](figures/fig3_groom_first_marriage_heatmap.png)

The blue heatmap shows first-marriage registration counts for grooms across four age groups. Darker cells represent higher registration counts.

**Main insight:** The 25–34 group remained the largest cohort, while the distribution also shows a meaningful presence of first marriages among people aged 35–44.

---

## Project Purpose

### Outcomes

This project practises a complete real-world data science workflow, including:

- Formulating a clear and testable research question.
- Acquiring official public datasets.
- Structuring and integrating annual statistical records.
- Conducting exploratory data analysis.
- Producing targeted and readable visualisations.
- Drawing evidence-based conclusions from demographic data.

The project strengthens core data analytics competencies that are relevant to postgraduate study in financial technology and future data-driven professional roles.

### Skills Applied

- **Data structuring and integration:** Preparing annual official statistics for analysis.
- **Exploratory data analysis:** Using Jupyter Notebook and Pandas to identify patterns and trends.
- **Data visualisation:** Using Matplotlib and Seaborn to create a line chart and two heatmaps.
- **Statistical reasoning:** Interpreting time-series patterns in official demographic statistics.
- **Research communication:** Presenting methods, findings, and limitations clearly.

### Knowledge Developed

- Demographic concepts such as median age at first marriage and marriage-registration trends.
- Time-series analysis of social statistics.
- Comparison of patterns across spouse categories and age groups.
- Use of first-marriage age as an indicator of broader demographic change.

---

## Data Sources

The project uses official public data from:

1. [Macau Women's Statistical Database: Median age at first marriage](https://www.womendb.ias.gov.mo/www/ratio/search?ratioId=e477e16dbc104575ac5eb3e594af657a&lgType=tx-mo)
2. [Statistics and Census Service of the Macao SAR Government: Demographic Statistics](https://www.dsec.gov.mo/zh-MO/Statistic?id=101)

### Processed Datasets

| File | Description |
|---|---|
| `data/Median.xlsx` | Annual median age at first marriage for females and males, 2010–2025. |
| `data/Macau_Marriages.xlsx` | Marriage registrations organised by year, marriage type, spouse category, age group, and count. |

The marriage-registration data covers four age groups: `<25`, `25–34`, `35–44`, and `>=45`.

---

## Data Structuring and Integration

The official data were originally published as separate annual cross-tabulated reports covering 2010–2025. The annual records were consolidated into analysis-ready files.

The preparation process included:

1. Combining 16 years of source tables.
2. Converting marriage-count records into tidy long format:

   ```text
   Year | Marriage_Type | Spouse | Age_Group | Count
   ```

3. Standardising column names and data types.
4. Converting the year and registration counts to numeric values.
5. Sorting observations chronologically.
6. Keeping the median-age data as a separate pre-summarised dataset.

**Deliverables:** `Macau_Marriages.xlsx` and `Median.xlsx`.

---

## Exploratory Data Analysis

The analysis was conducted in `notebooks/Macau_Marriages.ipynb`.

The main steps were:

1. Import `Macau_Marriages.xlsx` and `Median.xlsx` into Pandas DataFrames.
2. Filter the marriage dataset to retain only `First Marriage` records.
3. Remove rows where `Age_Group` equals `Total` to avoid double counting in the heatmaps.
4. Convert the age groups into an ordered categorical variable:

   ```text
   <25 → 25–34 → 35–44 → >=45
   ```

5. Group the records by `Year` and `Age_Group` for `Bride` and `Groom` separately.
6. Reshape the grouped results into two-dimensional matrices.
7. Fill missing combinations with zero.
8. Generate one line chart and two gender-separated heatmaps.

The line chart was selected to show changes in median age over time. The heatmaps were selected to show year-by-year shifts in the distribution of first-marriage registrations across age groups.

---

## Methodology

| Stage | Method | Output |
|---|---|---|
| Data collection | Official public demographic statistics | Annual source records |
| Data preparation | Consolidation, cleaning, type conversion, and chronological sorting | Two processed Excel datasets |
| Filtering | First-marriage records only; total rows excluded | Analysis-ready subset |
| Aggregation | Group by year, spouse category, and age group | Bride and groom matrices |
| Visualisation | Matplotlib line chart and Seaborn heatmaps | Three figures |
| Interpretation | Comparison of long-term age and registration patterns | Evidence-based conclusion |

---

## Conclusion

The results indicate that the age of first marriage in Macau was delayed between 2010 and 2025.

The median age at first marriage rose from 26.0 to 30.0 years for females and from 28.1 to 31.5 years for males. Males consistently married later than females according to the median-age series. Although both series contain short-term year-to-year fluctuations, the overall direction is upward.

The two heatmaps provide supporting distributional evidence. First-marriage registrations among people under 25 declined, while registrations in the 35–44 and 45-or-above groups became more prominent. The 25–34 age group nevertheless remained the largest cohort for both brides and grooms. Together, the three visualisations support the conclusion that first marriage increasingly occurred at older ages in Macau during the study period.

---

## Project Criteria for Success

| Status | Criterion | Evidence Provided |
|:---:|---|---|
| ✅ | Specify the study region and domain | **Region:** Macau. **Domain:** First marriage and demographic statistics. |
| ✅ | State a clear research question | “Is the Age of First Marriage in Macau Delayed?” |
| ✅ | Use at least two available dataset sources | Official data from the Macau Women's Statistical Database and the Statistics and Census Service. |
| ✅ | Perform data preparation and EDA | Annual records were restructured, integrated, filtered, ordered, grouped, and explored in Jupyter Notebook. |
| ✅ | Produce visualisations | One line chart and two spouse-category heatmaps were generated. |
| ✅ | Draw a conclusion | The datasets and visualisations provide evidence that the first-marriage age in Macau was delayed. |

---

## Project Collaboration

| Student | Division of Work | Project Role |
|---|---|---|
| MC640971 Zhu Kerui | Exploratory data analysis; visualisation design and generation; interpretation of analytical outputs. | Project Progress Tracker; Project Analyst |
| MC642124 Wong Mei Kei | Background research; dataset-suitability evaluation; data structuring; drafting proposal sections. | Project Coordinator; Project Scribe |

### Collaboration Approach

Both members jointly discussed the project framework, research question, and proposal content. Both members also cross-checked the datasets, visual outputs, and final interpretations to support consistency and reliability.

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
└── .gitignore
```

---

## How to Run the Notebook

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/macau-first-marriage-age-analysis.git
cd macau-first-marriage-age-analysis
```

Replace `YOUR-USERNAME` with the GitHub account name.

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

**Windows:**

```bash
.venv\Scripts\activate
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

### 3. Install the required packages

```bash
pip install -r requirements.txt
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/Macau_Marriages.ipynb
```

Run all cells from top to bottom. The notebook reads the files in `data/` and saves the generated images in `figures/`.

---

## Requirements

Create a `requirements.txt` file containing:

```text
jupyter
pandas
openpyxl
matplotlib
seaborn
```

---

## Project Deliverables

- [Jupyter Notebook](./notebooks/Macau_Marriages.ipynb)
- [Preliminary Project Proposal](./CISC7204-Assgn01-MC64212-PreliminaryProjectProposal.pdf)
- [Marriage Registration Dataset](./data/Macau_Marriages.xlsx)
- [Median First-Marriage Age Dataset](./data/Median.xlsx)
- [Figure 1](./figures/fig1_median_age_first_marriage.png)
- [Figure 2](./figures/fig2_bride_first_marriage_heatmap.png)
- [Figure 3](./figures/fig3_groom_first_marriage_heatmap.png)

---

## Limitations

- The analysis is descriptive and does not establish a causal relationship between delayed marriage and economic, cultural, housing, education, or employment factors.
- Registration counts may be affected by demographic change, migration, population size, and unusual events during individual years.
- The age groups are broad, so variation within each group is not visible.
- The analysis focuses on registered marriages and does not represent every type of partnership or household arrangement.

---

## Course Information

- **Course:** CISC7204-001-B Data Science and Data Visualization
- **Assessment:** Assignment 1 Project Proposal
- **Study period:** 2010–2025
- **Status:** Completed

---

## References

- Macau Women's Statistical Database. *Median age at first marriage*. Retrieved September 19, 2026, from [https://www.womendb.ias.gov.mo/www/ratio/search?ratioId=e477e16dbc104575ac5eb3e594af657a&lgType=tx-mo](https://www.womendb.ias.gov.mo/www/ratio/search?ratioId=e477e16dbc104575ac5eb3e594af657a&lgType=tx-mo)
- Statistics and Census Service of the Macao SAR Government. *Demographic statistics*. Retrieved September 19, 2026, from [https://www.dsec.gov.mo/zh-MO/Statistic?id=101](https://www.dsec.gov.mo/zh-MO/Statistic?id=101)

---

<p align="center">
  Developed as part of CISC7204 Data Science and Data Visualization.
</p>
