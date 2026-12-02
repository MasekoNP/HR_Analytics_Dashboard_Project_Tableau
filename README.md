# HR Analytics Dashboard | Employee Attrition Analysis

## Project Overview

This project explores employee attrition and workforce characteristics through an interactive **Tableau HR Analytics Dashboard**. It uses employee-level HR data to examine where attrition occurs and how it varies across demographic and organisational dimensions, including gender, age group, department, education field and job satisfaction.

The purpose of the dashboard is to turn HR data into an accessible visual summary that can support workforce monitoring and help identify areas that may warrant further investigation. Rather than treating attrition as a single organisation-wide figure, the analysis breaks it down into different employee groups to make patterns easier to explore.

## Business Problem

Employee turnover can affect workforce stability, operational continuity and the resources required to recruit and train replacement employees. HR teams therefore need to understand not only how many employees leave, but also how attrition is distributed across the workforce.

This project addresses the following broad business question:

> **What patterns can be observed in employee attrition, and how does attrition differ across demographic and organisational groups?**

The dashboard provides a descriptive view of the available HR data. It can help stakeholders identify groups with comparatively higher attrition and formulate questions for further HR investigation. The visualisations show associations and distributions; they do not establish the causes of employee turnover.

## Project Objectives

- Summarise the workforce using employee and attrition-related KPIs.
- Examine attrition by gender.
- Compare attrition across age groups and gender.
- Explore how attrition is distributed across departments.
- Investigate attrition across education fields.
- Review job satisfaction ratings across the available employee data.
- Present the analysis in a consolidated Tableau dashboard to make the findings easier to explore.

## Dataset

The Tableau workbook uses a data source labelled **HR Data**, with the underlying file identified in the workbook as `HR Data.csv`.

The fields available in the workbook cover several areas:

| Data area | Example fields |
|---|---|
| Employee information | Employee Number, emp no, Age, Gender, Marital Status |
| Organisational information | Department, Job Role, Business Travel |
| Education | Education, Education Field |
| Attrition | Attrition, CF_attrition label |
| Job experience | Total Working Years, Years At Company, Years In Current Role, Years With Curr Manager |
| Employee satisfaction | Job Satisfaction, Environment Satisfaction, Relationship Satisfaction, Work Life Balance |
| Compensation and performance | Monthly Income, Daily Rate, Hourly Rate, Percent Salary Hike, Performance Rating |
| Other HR measures | Training Times Last Year, Num Companies Worked, Distance From Home, Stock Option Level |

The workbook also contains calculated fields used to support the analysis. The data dictionary above is illustrative rather than exhaustive.

### Data considerations

- The workbook uses employee-level HR records and includes both demographic and employment-related attributes.
- `Attrition` is used to distinguish employees recorded as having left from those who have not.
- The workbook includes calculated fields for attrition count, attrition rate and active employees.
- The workbook includes an age-band field and an age-bin parameter for age-based analysis.
- The README does not state a dataset size, reporting period or numerical findings because these details are not established by the workbook metadata inspected for this documentation.

## Dashboard Components

The workbook contains one dashboard, **HR Analytics dashboard**, supported by seven worksheets.

### 1. KPI

Provides a high-level summary using calculated measures, including:

- **Attrition count:** the number of records classified as attrition cases.
- **Attrition rate:** attrition count divided by the sum of Employee Count.
- **Active employees:** total Employee Count less attrition count.

These measures give the dashboard an overall workforce and attrition summary before users explore the breakdowns.

### 2. Attrition by Gender

Examines attrition across gender categories. This view supports comparison of the attrition pattern between the gender groups represented in the dataset.

### 3. Attrition Rate by Gender for Different Age Groups

Combines gender and age-group dimensions to examine how attrition rates vary across age categories. It provides a more detailed demographic view than the gender breakdown alone.

### 4. Department Attrition

Breaks down attrition by department. This allows users to compare departments and identify where attrition is more concentrated in the available data.

### 5. Education Field Attrition

Explores attrition across education fields. This view supports comparison of employee attrition across the education specialisations represented in the dataset.

### 6. Job Satisfaction Rating

Examines job satisfaction ratings using the Job Satisfaction field, with employee and job-role dimensions available in the worksheet. It adds an employee-experience perspective to the dashboard.

### 7. Number of Employees per Age Group

Shows the distribution of employees across age groups. This provides workforce context for interpreting the age-based attrition analysis.

## Calculated Fields

The workbook contains the following principal calculated fields.

### Attrition Count

```tableau
IF [Attrition] = "Yes" THEN 1
ELSE 0
END
```

Assigns a value of `1` to an employee record where Attrition is `"Yes"` and `0` otherwise. Summing this field produces the attrition count.

### Attrition Rate

```tableau
SUM([Calculation_0171524921597952]) / SUM([Employee Count])
```

Divides the total attrition count by the total Employee Count. The result is a proportion and can be formatted as a percentage in Tableau.

### Active Employees

```tableau
SUM([Employee Count]) - SUM([Calculation_0171524921597952])
```

Calculates the number of active employees by subtracting attrition count from total Employee Count.

### Age Grouping

The workbook includes an age-band field (`CF_age band`) and an age-bin field (`Age (bin)`). A parameter named `Bin size` is also present in the workbook to support bin-size configuration. These fields support age-based grouping and comparison in the worksheets.

## Analytical Questions

The dashboard is designed to help explore questions such as:

1. How many employees are represented in the workforce summary, and how many are classified as attrition cases?
2. What is the overall attrition rate calculated from the available employee-count measure?
3. How does attrition differ across gender groups?
4. Does the attrition pattern vary across age groups and gender?
5. Which departments account for more of the observed attrition?
6. How is attrition distributed across education fields?
7. What job satisfaction ratings are represented in the workforce?
8. How are employees distributed across age groups?

These questions are exploratory. Interpreting differences between groups should take account of group sizes and the limitations of the available data.

## Tools and Technologies

- **Tableau Desktop** – data visualisation, calculated fields, worksheets and dashboard development.
- **HR Data (`HR Data.csv`)** – employee-level dataset used by the workbook.
- **Tableau packaged workbook (`.twbx`)** – packaged project file containing the Tableau workbook and its packaged data extract.

## Skills Demonstrated

- HR and workforce analytics
- Employee attrition analysis
- Exploratory data analysis
- KPI development and calculated fields
- Demographic and departmental analysis
- Data visualisation and dashboard design
- Translating business questions into analytical views
- Communicating data through interactive reporting

## How to View the Project

1. Download or clone this repository.
2. Locate the `HR Analytics Project.twbx` packaged workbook.
3. Open the file using Tableau Desktop or a compatible Tableau application.
4. Open the **HR Analytics dashboard** from the workbook's dashboard section.
5. Explore the individual worksheets to review the underlying views.

Because the project is saved as a `.twbx` packaged workbook, the workbook and its packaged data extract are included in the file. Availability of all functionality may depend on the Tableau version and environment used to open it.

## Key Takeaways

This project demonstrates how employee-level HR data can be organised into a dashboard that examines attrition from multiple perspectives. Combining overall KPIs with demographic, departmental, education and job-satisfaction views gives HR stakeholders a more structured way to explore workforce patterns.

The dashboard is intended as a descriptive analytical tool. Any decisions about retention initiatives should be supported by additional investigation, appropriate organisational context and, where possible, further data.

## Limitations and Further Improvements

Potential next steps for extending the analysis include:

- Add a clearly stated data period and a data dictionary describing each field.
- Include validated headline values and concise, evidence-based findings.
- Add filters for relevant employee attributes to support more focused exploration.
- Investigate relationships between attrition and factors such as overtime, tenure, job satisfaction, work-life balance and compensation.
- Compare attrition rates using clearly defined denominators and account for differences in group sizes.
- If suitable date information is available, examine attrition trends over time.
- Validate findings with HR subject-matter experts before using them to inform policy or retention decisions.

## Repository Contents

```text
HR-Analytics-Project/
│
├── HR Analytics Project.twbx
└── README.md
```

*Update the repository structure above if you add screenshots, source data documentation or other project files.*

---

**Project type:** HR Analytics | Employee Attrition | Data Visualisation  
**Primary tool:** Tableau
