# Student Performance EDA and Duka Board Visual Report

## Project Overview

This project presents two data analysis engagements completed using Python.

**Engagement 1: Student Performance EDA**

An exploratory data analysis of student performance data generated using 1,200 student records. The analysis investigates academic performance, attendance, study hours, gender, school type and county to identify learners who may need additional academic support.

**Engagement 2: Duka Electronics Board Report**

An analysis of Duka Electronics sales data covering January–June 2026. The project transforms sales data into an executive-style visual report to help management understand revenue patterns across products, branches, sales channels and months.

## Project Objectives

- Apply the five-step EDA framework to student performance data.
- Identify patterns and factors associated with student academic performance.
- Compare student performance across different demographic and school categories.
- Analyse Duka Electronics revenue performance.
- Develop clear, insight-driven visualisations.
- Produce a one-page board report and an interactive dashboard.

## Tools and Technologies

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Looker Studio

<<<<<<< HEAD

## Project Structure

```text
plp-da-a4-student-eda-and-board-report/
│
├── README.md
├── generate_data.py
├── student_eda.ipynb
├── board_report.ipynb
├── dashboard.md
├── requirements.txt
│
├── figures/
│   ├── study_hours_histogram.png
│   ├── average_score_by_county.png
│   ├── average_score_by_school_type.png
│   ├── monthly_revenue.png
│   ├── product_revenue.png
│   ├── branch_revenue.png
│   ├── channel_revenue.png
│   ├── before.png
│   └── after.png
│
└── reports/
    └── duka_board_report.png
```

## Engagement 1: Student Performance EDA

The student dataset was analysed using five EDA steps:

1. **Structure:** Examining dataset dimensions, variables, data types and data quality.
2. **Univariate:** Analysing numerical and categorical variables, distributions and outliers.
3. **Bivariate:** Exploring relationships between academic scores and other variables.
4. **Multivariate:** Comparing performance across school types, attendance bands and study-hour quartiles.
5. **Hypotheses and Trends:** Examining relationships between study hours and average scores using correlation and linear regression.

### Key Student EDA Insights

1. **Overall performance:** Students recorded a mean score of 72.01 and a median of 71.67, with scores ranging from 48.33 to 100.
2. **Study hours:** Average scores generally increase with study hours, suggesting a positive association between study time and academic performance.
3. **Attendance:** Higher attendance rates generally correspond with higher average scores, indicating a positive association.
4. **School type:** Private schools recorded an average score of 76.01 compared with 70.46 in public schools, a difference of 5.55 points.
5. **At Risk learners:** Nairobi had the highest proportion of At Risk learners at 9.24%, while Nakuru had the lowest at 6.44%.

### Student Support Recommendations

Recommendations are based on the observed academic performance patterns and group comparisons. The findings will help identify learners and groups that may benefit from targeted academic support.

## Engagement 2: Duka Electronics Board Report

The Duka Electronics analysis examines sales performance across five branches, several product categories and three sales channels during the first half of 2026.

### Key Business Findings

- Total revenue was KES 71,792,500 from 1,000 orders.
- A total of 3,012 units were sold.
- Laptops contributed 57.85% of revenue, followed by tablets at 26.95%.
- Nairobi contributed the highest branch revenue share at 36.36%.
- In-store sales accounted for 57.07% of revenue, while online sales contributed 31.74%.
- April recorded the highest monthly revenue contribution at 18.83%.

### One-Page Board Report

The following report summarises the main Duka Electronics sales findings.

![Duka Electronics H1 2026 Board Report](reports/duka_board_report.png)

### Board Summary

Duka Electronics generated KES 71,792,500 from 1,000 orders and sold 3,012 units between January and June 2026. Revenue was concentrated in laptops and tablets, which contributed 57.85% and 26.95% respectively. Nairobi was the strongest branch, accounting for 36.36% of revenue, while Eldoret contributed 12.32%. In-store sales remained the largest channel at 57.07%, followed by online sales at 31.74% and phone orders at 11.20%. April recorded the highest monthly revenue contribution at 18.83%, while June recorded the lowest at 15.19%. These results suggest that management should protect availability of the leading products, examine the practices supporting Nairobi’s performance, and investigate opportunities to strengthen Eldoret and online sales. The board should also review the factors behind April’s performance and the lower contribution in June. The analysis describes revenue, not profit, and does not account for operating costs, discounts, returns, or margins. The dataset covers six months and patterns do not establish causes.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Veekilonzi/plp-da-a4-student-eda-and-board-report.git
```

### 2. Open the project folder

```bash
cd plp-da-a4-student-eda-and-board-report
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Generate the datasets

```bash
python generate_data.py
```

### 5. Open the notebooks

Open the following notebooks in Jupyter Notebook or VS Code:

- `student_eda.ipynb`
- `board_report.ipynb`

Run the notebook cells from top to bottom.

## Dashboard

The interactive Duka Electronics dashboard is documented in `dashboard.md`, including the Looker Studio link and screenshots.

## Author

# **Veronica Kilonzi**

## Project Files

- `generate_data.py` – Generates the student performance and Duka Electronics datasets.
- `student_eda.ipynb` – Student performance exploratory data analysis.
- `board_report.ipynb` – Duka Electronics board report and chart makeover.
- `figures/` – Exported charts.
- `reports/` – Final one-page board report.
- `dashboard.md` – Looker Studio dashboard link and screenshots.
- `requirements.txt` – Required Python libraries.

## Author

Veronica Kilonzi

> > > > > > > aa5009f0d0ab6c60441ad1d17fbe2bb4548a7371
