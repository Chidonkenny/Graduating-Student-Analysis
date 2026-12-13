## Graduating Student Analysis 2

ESUT Computer Science Graduating Students Dashboard (2022/2023)

An interactive Excel dashboard analysing **171 graduating 400-level Computer Science students** at Enugu State University of Science and Technology (ESUT), 2022/2023 session.

![Dashboard Preview](images/dashboard-preview.png)

---

## Table of Contents

- [Objective](#objective)
- [Dataset](#dataset)
- [Tools Used](#tools-used)
- [Dashboard Features](#dashboard-features)
- [Key Insights](#key-insights)
- [Recommendations](#recommendations)
- [Methodology](#methodology)
- [How to Use](#how-to-use)
- [Repository Structure](#repository-structure)
- [Data Privacy](#data-privacy)
- [Author](#author)

---

## Objective

To understand the make-up of the 2022/2023 graduating Computer Science class and answer questions such as:

- How many students are graduating?
- What is the gender distribution of the class?
- Which states do students come from?
- Through which route (UTME, Direct Entry, Re-deployment) were students admitted?

## Dataset

| Item | Detail |
|---|---|
| Source | Form responses collected from graduating students |
| Records | 171 students |
| Key fields | State of Origin, Mode of Entry, Sex |
| Session | 2022/2023 |

See [`data/data_dictionary.md`](data/data_dictionary.md) for a full description of each column.

## Tools Used

- **Microsoft Excel**
- **Power Query** (data cleaning and transformation)
- **Pivot Tables and Pivot Charts**
- **Slicers** (interactive filtering)

## Dashboard Features

- **KPI:** total graduating students (171)
- **Slicers:** State of Origin, Mode of Entry, Sex
- **Students by State:** column chart
- **Gender:** column chart
- **Mode of Entry:** column chart
- **Percentage Contribution:** pie chart of the male/female split

All visuals update together when a slicer is applied.

## Key Insights

1. **Male-dominated cohort:** about 87% male and 13% female (roughly 149 vs 22 students).
2. **Strong local concentration:** Enugu State accounts for roughly two-thirds of the class (about 115 students). Imo, Abia and Anambra follow, and all other states contribute only a handful each.
3. **UTME is the main entry route:** the large majority were admitted through UTME, while Direct Entry and Re-deployment make up a small share.

> Figures are read from the dashboard charts and are approximate. Use the slicers or the pivot tables for exact counts.

## Recommendations

**For the institution / department**

- Run outreach and mentorship programmes to encourage more female students into Computer Science.
- Broaden recruitment beyond Enugu State and the South-East.
- Review why Direct Entry and Re-deployment numbers are low and how those routes are promoted.
- Track admitted vs graduating numbers by gender and state to understand retention.

**For the dashboard**

- Sort the state chart from highest to lowest or group small states as "Others".
- Add data labels to all charts.
- Add more KPI cards (top state, % UTME, male-to-female ratio).
- Add a year slicer to compare sessions.

## Methodology

1. Collected responses through an online form.
2. Cleaned the data (standardised state names, removed duplicates, fixed inconsistent entries) using Power Query.
3. Built pivot tables for state, gender and mode of entry.
4. Created pivot charts and connected the slicers to all pivots.
5. Designed the dashboard layout and theme.

More detail is in [`docs/methodology.md`](docs/methodology.md).

## How to Use

1. Download [`dashboard/ESUT_CS_Dashboard_2022_2023.xlsx`](dashboard/ESUT_CS_Dashboard_2022_2023.xlsx).
2. Open it in Microsoft Excel (desktop version recommended) and enable editing/content if prompted.
3. Go to the **DASHBOARD** sheet.
4. Click any slicer button (State, Mode of Entry, Sex) to filter the charts. Click the clear-filter icon to reset.

## Repository Structure

```
esut-cs-graduating-students-dashboard/
├── README.md
├── LICENSE
├── .gitignore
├── data/
│   ├── raw/
│   ├── cleaned/
│   └── data_dictionary.md
├── dashboard/
│   └── ESUT_CS_Dashboard_2022_2023.xlsx
├── docs/
│   ├── methodology.md
│   ├── insights.md
│   └── dashboard_design.md
└── images/
    ├── dashboard-preview.png
    └── charts/
```

## Data Privacy

This project involves information about real students. All personal identifiers (names, matriculation numbers, phone numbers, emails) have been **removed**, and only anonymised or aggregated data is shared in this repository.

## Author

**Nnamani Chimaobi Kenneth**
Data Analyst | Lagos, Nigeria

- GitHub: [Chidonkenny](https://github.com/Chidonkenny)
- LinkedIn: [Chimaobi Nnamani](https://www.linkedin.com/in/chimaobi-nnamani-353514280)
- Email: _chimaobikenneth6@gmail.com_

---

If you found this project useful, consider giving it a star.
