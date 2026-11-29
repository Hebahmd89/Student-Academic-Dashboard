
# Student Academic Dashboard

## Project Overview

An interactive Power BI dashboard developed to explore student academic outcomes, identify historical dropout patterns, and support evidence-based academic and financial decisions through data visualization and machine learning.

## Project Objectives

- Analyze student academic outcomes and dropout patterns.
- Identify student groups and academic programs with higher historical dropout rates.
- Evaluate machine learning performance in detecting dropout cases.
- Identify academic, enrollment, and financial support priorities.

## Dataset

- **Source:** UCI Machine Learning Repository — Realinho et al. (2021).
- **Total Students:** 4,424
- **Original Variables:** 37
- **Enrollment Period:** 2008/2009 – 2018/2019
- **Target Categories:** Graduate, Dropout, and Enrolled.

## Dashboard Pages

### Page 1: Student Academic Outcomes Overview

- Key academic outcome indicators.
- Dropout rates by admission and academic grades.
- Academic programs with the highest dropout rates.
- Dropout rates by attendance schedule.
- Academic outcomes by age group and gender.

### Page 2: Dropout Patterns & Student Support

- Machine learning dropout detection performance.
- Dropout rates by course approval level.
- Changes in course approval rates.
- Dropout rates by tuition status.
- Dropout rates by course enrollment level.
- Student support priorities.

## Interactive Features

- Dynamic filters.
- Semester and academic period selection.
- Interactive tooltips.
- Reset filters.
- Dynamic KPIs and visualizations.

## Machine Learning Model

Random Forest was selected based on its higher Macro F1 score and stronger dropout detection performance.

| Evaluation Metric | Result |
|---|---:|
| Accuracy | 77.18% |
| Macro F1 | 72.58% |
| Dropout Precision | 82.61% |
| Dropout Recall | 73.59% |
| Dropout F1 | 77.84% |

The independent test set contains 885 students, including 284 actual dropout cases. The model correctly identified 209 dropout cases and missed 75 cases.

## Repository Structure

- `Student_Academic_Dashboard.Report/` — Power BI report files.
- `Student_Academic_Dashboard.SemanticModel/` — Semantic model and measures.
- `data/` — Project data files.
- `Student_Academic_Dashboard.pbip` — Power BI project file.
- `README.md` — Project documentation.

## How to Run

1. Clone or download this repository.
2. Open `Student_Academic_Dashboard.pbip` using Power BI Desktop.
3. Verify the data source paths if required.
4. Explore the dashboard pages and interactive features.

## Limitations and Responsible Use

- Historical data from a single institution limits generalizability.
- Historical associations do not establish causation.
- The model requires data from both semesters, limiting early prediction.
- Model results should support, not replace, academic judgment.
- Student data should be used to provide support, not to label or penalize students.

## Project Team

- Heba Balharith
- Jawhara AL Masaabi

## Academic Information

- **Course:** Data Visualization
- **University:** Najran University
- **Supervisor:** Dr. Adel Abdullah
