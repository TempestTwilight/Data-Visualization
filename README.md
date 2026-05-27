# EDA Portfolio

**Exploratory Data Analysis projects by a first-year AI & Data Science student.**

Focused on uncovering patterns, testing assumptions, and telling stories with data — using Python's core data science stack.

---

## Tech Stack

![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Manipulation-150458?logo=pandas&logoColor=white)
![seaborn](https://img.shields.io/badge/seaborn-Statistical%20Viz-4C72B0?logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-Plotting-11557C?logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?logo=numpy&logoColor=white)

---

## Projects

### 1. Student Performance Analysis
**Status:** 🚧 In Progress &nbsp;|&nbsp; **Domain:** Education

An exploratory analysis of student exam scores across math, reading, and writing. Investigates how factors like parental education, lunch type, and test preparation relate to pass rates and grades.

**Highlights:**
- Pass/fail classification across three subjects (threshold-based grading)
- Feature engineering: total marks, overall percentage, letter grades (A–F)
- Cross-tabulation of grades against parental education levels
- Distribution analysis of scores by demographic groups

**Tools:** pandas, matplotlib, seaborn, numpy

---

### 2. Netflix Content Analysis
**Status:** 🚧 In Progress &nbsp;|&nbsp; **Domain:** Entertainment / Streaming

Exploration of Netflix's catalog — content types, country of origin, ratings, release patterns, and genre breakdowns.

**Planned analyses:**
- Movie vs. TV show ratio and trends over time
- Top content-producing countries
- Rating distribution and target age groups
- Genre popularity and diversity

**Tools:** pandas, matplotlib, seaborn, plotly, missingno

---

## Repository Structure

```
EDA_Portfolio/
├── Student_Data/
│   ├── studentPerformance.ipynb   # Full EDA notebook
│   └── StudentsPerformance.csv    # Dataset
├── Netflix/
│   ├── netflix.ipynb              # Netflix EDA (in progress)
│   └── netflix_titles.csv         # Dataset
└── README.md                      # This file
```

## Setup

```bash
git clone https://github.com/<your-username>/eda-portfolio.git
cd eda-portfolio
uv sync
uv run jupyter notebook
```

## About Me

I am a first-year student at the Vishwakarma University, Pune who is very interested in the various trends and patterns in data. I work on EDA projects to hone my analytical skills while learning about how data influences decision making. Each project goes from raw data to actionable insights — with clean code, clear visualizations, and honest interpretation.
---
