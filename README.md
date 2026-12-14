## Graduating Student Analysis

ESUT Computer Science Graduating Students Dashboard (2022/2023)

An interactive Excel dashboard analysing **171** graduating 400-level **Computer Science students** at Enugu State University of Science and Technology (ESUT), 2022/2023 session.

<img width="1546" height="819" alt="Student Dashboard" src="https://github.com/user-attachments/assets/447af591-1b68-492d-a38a-7d430ba74dba" />
<img width="1576" height="845" alt="Student Information" src="https://github.com/user-attachments/assets/837dd46f-f9ed-4d6d-ab72-fd90294a8b7c" />

---

## Table of Contents

- [Objective](#objective)
- [Dataset](#dataset)
- [Tools Used](#tools-used)
- [Dashboard Features](#dashboard-features)
- [Insights](#insights)
- [Recommendations](#recommendations)
- [Methodology](#methodology)
- [How to Use](#how-to-use)
- [Repository Structure](#repository-structure)
- [Data Privacy](#data-privacy)
- [Author](#author)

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

## Tools Used

- **Microsoft Excel**
- **Power Query** (data cleaning and transformation)
- **Pivot Tables and Pivot Charts**
- **Slicers** (interactive filtering)

## Functions
``` Excel
=FILTER(C22:N192,ISNUMBER(SEARCH(C17,F22:F192)),"Not Found")
```
Returns Student information

``` Excel
=SUBTOTAL(102,Table2[MATRICULATION NUMBER])
```
Counts the number of students controlled by the slicers

## Dashboard Features

- **KPI:** total graduating students (171)
- **Slicers:** State of Origin, Mode of Entry, Sex
- **Students by State:** column chart
- **Gender:** column chart
- **Mode of Entry:** column chart
- **Percentage Contribution:** pie chart of the male/female split

All visuals update together when a slicer is applied.

## Insights

1. **Male-dominated cohort:** about 87% male and 13% female (roughly 149 vs 22 students).
2. **Strong local concentration:** Enugu State accounts for roughly two-thirds of the class (with 140 students). Imo, Abia and Anambra follow, and all other states contribute only a handful each.
3. **UTME is the main entry route:** the large majority were admitted through UTME, while Direct Entry and Re-deployment make up a small share.

> Figures are read from the dashboard charts and are approximate. Use the slicers or the pivot tables for exact counts.

## Recommendations

**For the institution / department**

- Run outreach and mentorship programmes to encourage more female students into Computer Science.
- Broaden recruitment beyond Enugu State and the South-East.
- Review why Direct Entry and Re-deployment numbers are low and how those routes are promoted.
- Track admitted vs graduating numbers by gender and state to understand retention.

## Methodology

1. Collected responses through an online form.
2. Cleaned the data (standardised state names, removed duplicates, fixed inconsistent entries) using Power Query.
3. Built pivot tables for state, gender and mode of entry.
4. Created pivot charts and connected the slicers to all pivots.
5. Designed the dashboard layout and theme.

## How to Use

[Watch Here](https://github.com/user-attachments/assets/96dbf759-7c7a-48d2-97e5-6d5856db2d04)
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

This project involves information about real students. All personal identifiers (names, matriculation numbers, phone numbers, emails) is shared in this repository.

## Author

**Nnamani Chimaobi Kenneth**
Data Analyst | Lagos, Nigeria

- GitHub: [Chidonkenny](https://github.com/Chidonkenny)
- LinkedIn: [Chimaobi Nnamani](https://www.linkedin.com/in/chimaobi-nnamani-353514280)
- Email: _chimaobikenneth6@gmail.com_

---

👍💻
