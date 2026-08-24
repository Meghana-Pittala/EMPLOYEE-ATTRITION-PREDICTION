HR Analytics Salary Overview & Attrition Risk Dashboard

An interactive HR Analytics dashboard built with Microsoft Power BI, supported by an employee dataset and an interactive attrition-risk prediction interface.

The project combines workforce reporting and exploratory attrition-risk analysis in one solution. The dashboard focuses on employee headcount, salary, satisfaction, attrition, department, location and performance-related indicators. The companion interactive HTML interface provides an employee-profile based attrition-risk estimator.

Project Title

HR Analytics Salary Overview Dashboard

Extended Analytics Component

HR Dashboard & Attrition Risk Predictor

Project Overview

Human Resource teams work with employee information such as department, job title, salary, experience, satisfaction, work mode and attrition status. Raw employee records can be difficult to interpret when HR managers need to compare departments, monitor workforce status or identify potential retention concerns.

This project converts employee-level data into an interactive Business Intelligence solution using Power BI. It also includes an interactive attrition-risk prediction interface that demonstrates how employee attributes can be used to estimate an employee's likelihood of attrition.

Main workflow

HR Employee Data
       ↓
Data Cleaning & Validation
       ↓
Power BI Data Model
       ↓
DAX Measures & KPIs
       ↓
Interactive HR Dashboard
       ↓
Attrition Risk Analysis / Prediction

Key Objectives

Analyze employee workforce structure.

Monitor active and inactive employees.

Analyze salary and compensation patterns.

Compare employee satisfaction across departments.

Examine employee distribution by gender, department and location.

Analyze performance and tenure-related indicators.

Monitor attrition counts and workforce risk.

Provide interactive filtering through departments and locations.

Demonstrate an attrition-risk prediction workflow.

Present HR insights through an accessible dashboard.

Dataset

The main dataset supplied with this repository is:

HRDATA1.csv

Dataset size

The CSV contains 5,652 employee records and 25 columns.

Main fields

Field

Description

EmployeeID

Unique employee identifier

FULLNAME

Employee full name

Gender

Employee gender

Age

Employee age

Department

Employee department

JobTitle

Employee job role/title

Hire_date

Employee joining date

Location

Employee work location

Annual Salary

Annual salary

MaritalStatus

Marital status

EducationLevel

Education level

PerformanceRating

Performance rating

Attrition

Attrition status

YearsAtCompany

Years spent at the company

OverTime

Overtime indicator

Training Hours

Training hours

ManagerName

Reporting manager

Workmode

Remote / Hybrid / Onsite

LastPromotionDate

Last promotion date

SatisfactionScore

Employee satisfaction score

Flight risk

Workforce-risk indicator

Employement Status

Active / Inactive status

The CSV also contains First Name, Last name and an unnamed trailing column. These should be reviewed during data-cleaning and modelling rather than automatically used as dashboard dimensions.

Important Data-Quality Notes

The source employee dataset contains missing values and category inconsistencies that should be checked before final dashboard refresh.

Examples include:

Missing gender values.

Missing salary values.

Missing satisfaction/performance values.

Missing attrition values.

Missing work-mode values.

Department labels with inconsistent capitalization such as FINANCE / Finance.

Department labels such as Sales / SALES.

Similar capitalization differences in other departments.

An unnamed trailing column.

For production use, department and category labels should be standardized before creating final aggregations.

Dataset Snapshot

Based on the supplied HRDATA1.csv:

Employees: 5,652

Active employees: 3,688

Attrition = Yes: 1,964

Average annual salary: approximately 119,218

Average years at company: approximately 7.54

Average satisfaction score: approximately 3.28

Locations: 10

Job titles: 47 distinct values before category normalization

These values are descriptive statistics from the supplied CSV and may change after additional data cleaning.

Power BI Dashboard

The Power BI report is supplied as:

HR_Dashboard.pbix

The dashboard is intended to provide an HR overview through KPI cards, filters and department/location analysis.

Typical KPI areas

Active Employees

Average Salary

Attrition Count

Average Satisfaction Score

Interactive filters

The dashboard/interface uses HR dimensions such as:

Department

Location

Analytical dimensions

Department

Job Title

Gender

Location

Employment Status

Attrition

Work Mode

Performance Rating

Satisfaction Score

Years at Company

Attrition Risk Predictor

The repository also contains:

Index12.html

The HTML application is titled HR Dashboard — Attrition Risk Predictor and provides an interactive employee-profile based prediction interface.

The interface includes inputs such as:

Profile

Age

Gender

Marital status

Education level

Role

Department

Location

Work mode

Performance & tenure

Years at company

Performance rating

Satisfaction score

Training hours

Annual salary

Overtime

The predictor displays:

Estimated probability of attrition

Risk band

Factors contributing to the score

The interface describes the model as a teaching/demo model rather than a production HR decision tool.

Prediction Model Details

The supplied HTML implementation documents the following approach:

Model: Logistic Regression

Train/Test Split: 80/20

Random State: 42

Numeric features: standardized

Categorical features: one-hot encoded

Class balancing: applied

Model evaluation shown in the interface: approximately 68% accuracy

ROC-AUC shown: approximately 0.66

The HTML interface states that its predictor was trained on an employee subset extracted from the Power BI project and describes a base attrition rate of approximately 35% for that model dataset.

Important: the predictor's embedded model statistics should not automatically be interpreted as statistics for the complete HRDATA1.csv file. The dashboard HTML and CSV represent project artifacts that may have different row counts or preprocessing stages.

Repository Contents

Recommended GitHub structure:

HR-Analytics-Salary-Overview/
│
├── README.md
│
├── data/
│   └── HRDATA1.csv
│
├── powerbi/
│   └── HR_Dashboard.pbix
│
├── web/
│   └── Index12.html
│
├── sql/
│   └── hr_validation_queries.sql
│
├── documentation/
│   └── HR_Project_Report.docx
│
└── screenshots/
    ├── dashboard.png
    └── predictor.png

How to Run the Project

1. Power BI Dashboard

Open:

HR_Dashboard.pbix

If the report uses the CSV as its source:

Open the PBIX file in Power BI Desktop.

Check the data-source path.

Replace the source path with the local HRDATA1.csv path if required.

Refresh the dataset.

Verify relationships, data types and measures.

Review the dashboard visuals and slicers.

2. HTML Attrition Predictor

The predictor is a standalone HTML page.

Open:

Index12.html

in a modern web browser.

No server is required for the basic interactive interface unless additional deployment requirements are introduced.

Suggested Data-Cleaning Workflow

Before final dashboard deployment:

Step 1 – Remove unnecessary fields

Review fields such as:

Unnamed: 24

and determine whether they contain meaningful information.

Step 2 – Standardize categorical values

Normalize department values such as:

FINANCE → Finance
SALES → Sales
PROCUREMENT → Procurement

and apply similar normalization to other categories.

Step 3 – Handle missing values

Review missing:

Gender

Salary

Attrition

Satisfaction Score

Performance Rating

Workmode

Last Promotion Date

Use a documented business rule for each field.

Step 4 – Validate numeric fields

Check:

Age

Annual Salary

Performance Rating

Years at Company

Training Hours

Satisfaction Score

Step 5 – Validate employee identifiers

Confirm:

EmployeeID is not NULL
EmployeeID is unique

Example Power BI Measures

Total Employees

Total Employees =
COUNTROWS(HRDATA1)

Active Employees

Active Employees =
CALCULATE(
    [Total Employees],
    HRDATA1[Employement Status] = "Active"
)

Attrition Count

Attrition Count =
CALCULATE(
    [Total Employees],
    HRDATA1[Attrition] = "Yes"
)

Average Salary

Average Salary =
AVERAGE(HRDATA1[Annual Salary])

Average Satisfaction

Average Satisfaction =
AVERAGE(HRDATA1[SatisfactionScore])

Attrition Rate

Attrition Rate % =
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)

Business Questions Answered

The dashboard can help answer questions such as:

How many employees are currently active?

What is the average annual salary?

How many employees have left the organization?

Which departments have the largest workforce?

How does satisfaction vary by department?

How does salary vary across departments or roles?

Which locations contain more employees?

How does work mode vary across employees?

How does experience vary across the workforce?

Which employee profiles show higher attrition-risk indicators?

Visualization Strategy

The dashboard should prioritize visuals that answer clear HR questions.

KPI Cards

Used for high-level workforce indicators.

Bar / Column Charts

Useful for:

Employee count by department

Salary by department

Satisfaction by department

Attrition by department

Donut / Pie Charts

Useful for:

Gender distribution

Employment status

Work mode

Treemap

Useful for comparing departmental or role-level workforce concentration.

Detail Table

Useful for employee-level inspection and validation.

Prediction Interpretation

The attrition predictor should be treated as an analytical demonstration, not as an automated employment decision system.

A predicted risk score does not prove that an employee will leave. It represents a model-based estimate derived from the available input features.

The model should therefore be used for:

Exploratory HR analytics

Training and demonstration

Hypothesis generation

Retention-analysis support

It should not be used as the sole basis for:

Employee termination

Hiring decisions

Promotion decisions

Compensation decisions

Performance penalties

Limitations

The dataset contains missing and inconsistent values.

Some categorical fields require normalization.

The available variables may not capture all factors influencing attrition.

Historical data may contain bias.

The predictor is a demonstration model rather than a production HR decision system.

Model performance may change after data cleaning or when new data is introduced.

The supplied dashboard, CSV and HTML model may represent different preprocessing stages.

Future Scope

Possible extensions include:

Salary band analysis

Attrition trend analysis

Department-level retention analysis

Promotion and career-growth analytics

Training effectiveness analysis

Employee satisfaction modelling

Workforce forecasting

Advanced machine-learning models

Model explainability using SHAP or related methods

Power BI Row-Level Security

Automated data refresh

SQL Server data warehouse integration

Real-time or scheduled HR reporting

Technologies Used

Technology

Purpose

Microsoft Power BI

Dashboard, visualization and analytics

DAX

KPI and analytical calculations

Microsoft Excel / CSV

Employee dataset

HTML / CSS / JavaScript

Interactive attrition-risk interface

Python / Machine Learning

Logistic regression modelling workflow

SQL Server / SSMS

Optional database validation and structured storage

Project Files

File

Purpose

HR_Dashboard.pbix

Power BI HR dashboard

HRDATA1.csv

Employee dataset

Index12.html

Interactive attrition-risk predictor

README.md

Project documentation

Project Outcome

This project demonstrates an end-to-end HR analytics workflow that combines data preparation, Business Intelligence, employee analytics and introductory predictive modelling.

The result is a dashboard-driven HR solution that can be used to explore workforce structure and salary patterns while also demonstrating how employee attributes can be incorporated into an attrition-risk prediction interface.

Disclaimer

This project is intended for academic, educational and portfolio demonstration purposes.

The attrition prediction component should not be used as the sole basis for employment decisions. Real organizational deployment would require appropriate data governance, privacy controls, fairness evaluation, validation, monitoring and HR/legal review.

Author

Pittala Meghana

B.Tech – Data Science

Siddhartha Institute of Technology & Sciences


###preview:
**live demo:https://v0-employeeattritionandpredictionn.vercel.app/
