# Chicago Building Energy & Decarbonization Analytics

### End-to-End Business Intelligence | Energy Analytics | Investment Prioritization

![KNIME](https://img.shields.io/badge/KNIME-ETL-FDD800?style=flat-square)
![Excel](https://img.shields.io/badge/Excel-Data_Analysis-217346?style=flat-square)
![SAS](https://img.shields.io/badge/SAS-Statistical_Modelling-0078D4?style=flat-square)
![Power BI](https://img.shields.io/badge/Power_BI-Interactive_Analytics-F2C811?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-Data_Modelling-173B57?style=flat-square)

## Project Overview

This project develops an end-to-end analytical and business intelligence solution to support energy-efficiency and decarbonization investment decisions across Chicago's large building portfolio.

Using publicly available building energy benchmarking data, the project evaluates energy performance, greenhouse gas emissions, natural gas dependence, and reporting coverage to identify buildings that may benefit from targeted energy-efficiency improvements and electrification investments.

The analysis combines automated data preparation, statistical modelling, multi-criteria investment screening, and interactive Power BI reporting to translate complex building-level data into actionable business insights.

## Live Interactive Power BI Report

**[Explore the Interactive Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiODA5NDI0YmYtOTk2OS00MDUyLTkzNWUtNWQ5MWZlZTU2NzJhIiwidCI6ImVhODczMzkwLThjMWMtNDIzMS1hNzk5LTZiNWEwMjM1YjJlNiIsImMiOjN9)**

The report is publicly accessible without requiring a Microsoft account. Users can explore six analytical report pages, interact with visualizations, and filter results across building property categories.

## Project at a Glance

| Metric | Value |
|---|---:|
| Total listed buildings | 3,693 |
| Buildings with usable energy data | 2,582 |
| Buildings eligible for investment screening | 2,570 |
| Total reported GHG emissions in screening population | 4.59 million metric tons CO₂e |
| Usable energy data coverage | 69.92% |
| Priority buildings identified | 100 |
| Interactive Power BI report pages | 6 |

## Business Problem

Large buildings contribute substantially to urban energy consumption and greenhouse gas emissions. However, limited investment resources, differences in building characteristics, and incomplete benchmarking records make it difficult to determine where energy-efficiency and electrification initiatives should be prioritized.

This project addresses the following business questions:

- Does building age explain differences in energy performance?
- Which buildings and property categories contribute most to greenhouse gas emissions?
- Which building segments demonstrate the greatest dependence on natural gas?
- How do reporting gaps affect the reliability and coverage of investment decisions?
- Which buildings should be prioritized for further energy-efficiency and electrification assessment?

## Technology Stack

| Technology | Application |
|---|---|
| KNIME Analytics Platform | ETL, data cleaning, integration, feature engineering and investment scoring |
| Microsoft Excel | Exploratory analysis, descriptive statistics, data validation and sensitivity analysis |
| SAS | Multiple linear regression, diagnostic analysis and heteroskedasticity-robust inference |
| Power BI | Interactive dashboards, analytical reporting and decision support |
| Power Query | Data transformation and analytical data integration |
| DAX | Dynamic KPIs, calculated columns, analytical measures and cumulative emissions calculations |
| GitHub | Project documentation and artifact management |

## Data Sources

The project uses publicly available datasets from the City of Chicago Data Portal:

- [Chicago Energy Benchmarking Covered Buildings](https://data.cityofchicago.org/Environment-Sustainable-Development/Chicago-Energy-Benchmarking-Covered-Buildings/g5i5-yz37/about_data)
- Chicago Energy Benchmarking historical reporting data

The analysis focuses on the 2023 benchmarking year, integrating the covered-building directory with annual energy benchmarking records.

### Analytical Dataset Development

| Dataset | Records | Purpose |
|---|---:|---|
| Master dataset | 3,693 | Building inventory and reporting coverage analysis |
| Analytical dataset | 2,582 | Energy performance and statistical analysis |
| Screening dataset | 2,570 | GHG emissions analysis and investment scoring |
| Investment shortlist | 100 | Priority buildings for further assessment |

## End-to-End Analytical Workflow

```mermaid
flowchart TD
    A[Chicago Public Energy Data] --> B[KNIME ETL Pipeline]
    B --> C[Data Cleaning and Integration]
    C --> D[Feature Engineering and Validation]
    D --> E[Master Dataset - 3693 Buildings]
    E --> F[Analytical Dataset - 2582 Buildings]
    F --> G[Excel Exploratory Analysis]
    F --> H[SAS Statistical Modelling]
    F --> I[Screening Dataset - 2570 Buildings]
    I --> J[Weighted Investment Scoring]
    J --> K[Top 100 Priority Buildings]
    E --> L[Power BI Data Model]
    F --> L
    I --> L
    K --> L
    L --> M[Interactive Decision Support Report]
```

## Key Analytical Findings

### R1 — Building Energy Performance

The relationship between building age and weather-normalized energy use intensity was evaluated using descriptive statistics, correlation analysis, multiple linear regression, and outlier sensitivity analysis.

**Key findings:**

- Median energy use intensity was 79.55 kBtu/sq ft.
- Building age demonstrated an almost negligible overall correlation with energy use intensity (r = 0.0027).
- Property family explained substantially more variation in energy performance than building age alone.
- After controlling for property family, a 50-year difference in building age corresponded to an estimated increase of approximately 2.61 kBtu/sq ft.
- The regression model explained approximately 22.83% of the observed variation in energy use intensity.
- Outlier sensitivity analysis and HC3 robust standard errors were used to evaluate the stability of statistical conclusions.

**Business implication:** Prioritize buildings based on measured energy performance and comparable property categories rather than relying on building age alone.

### R2 — Greenhouse Gas Emissions

Emissions concentration and intensity were evaluated to identify high-impact building segments and opportunities for targeted emissions reduction.

**Key findings:**

- Total GHG emissions across 2,570 screening-eligible buildings were approximately 4.59 million metric tons CO₂e.
- The highest-emitting 10% of buildings accounted for 48.60% of total emissions.
- Multifamily and office buildings together contributed approximately 61.58% of total emissions.
- Healthcare buildings demonstrated the highest median GHG emissions intensity.
- High-emission outliers accounted for approximately 47.65% of total emissions, highlighting the importance of retaining genuine extreme observations.

**Business implication:** Combine targeted assessments of high-emitting buildings with property-specific energy-efficiency initiatives.

### R3 — Natural Gas Dependence

Natural gas consumption was evaluated to identify building segments that may benefit from further electrification feasibility assessments.

**Key findings:**

- 2,420 analytical buildings had valid natural gas records.
- 162 buildings had missing natural gas information.
- Average natural gas dependence among buildings with valid records was 59.55%.
- Median natural gas dependence was 63.03%.
- Multifamily buildings demonstrated the highest median natural gas share at approximately 69.86%.
- Office buildings had the highest proportion of missing natural gas records, at approximately 25.86%.

**Business implication:** Prioritize electrification assessments for highly gas-dependent buildings while improving the completeness of fuel consumption records.

### R4 — Reporting Coverage and Data Quality

Building reporting coverage was evaluated to understand analytical eligibility, missing records, and potential representation gaps.

**Key findings:**

- 69.92% of listed buildings had usable energy performance records.
- 1,111 buildings were excluded from the energy performance analytical population.
- 542 buildings were classified as not submitted.
- Municipal buildings demonstrated the lowest usable reporting coverage at approximately 61.68%.
- Reporting gaps varied considerably across property categories.

**Business implication:** Improve benchmarking participation, resolve classification gaps, and validate incomplete records before expanding investment decisions to the broader building population.

## Investment Prioritization Framework

A weighted, multi-criteria screening framework was developed to identify buildings demonstrating relatively high energy intensity, emissions intensity, and natural gas dependence within their respective property families.

| Screening Criterion | Weight |
|---|---:|
| Weather-normalized energy use intensity | 40% |
| GHG emissions intensity | 30% |
| Natural gas share | 30% |
| Total | 100% |

The screening methodology uses within-property-family percentile-based rankings to create a composite priority score ranging from 0 to 100.

Building age was excluded from the scoring framework because it demonstrated limited explanatory power as a standalone indicator of energy performance.

### Investment Screening Results

| Metric | Screening Population | Top 100 Shortlist |
|---|---:|---:|
| Buildings | 2,570 | 100 |
| Average energy use intensity | 88.62 | 166.84 |
| Average GHG emissions intensity | 7.25 | 11.47 |
| Average natural gas share | 55.86% | 78.18% |
| Average screening score | 49.59 | 91.00 |

Compared with the screening population, the shortlisted buildings demonstrated:

- 88.27% higher average energy use intensity.
- 58.21% higher average GHG emissions intensity.
- 22.32 percentage points higher average natural gas dependence.

The investment shortlist included 61 multifamily buildings, 14 educational buildings, 10 office buildings, 6 retail buildings, 4 institutional buildings, 3 hospitality buildings, and 2 healthcare buildings.

The framework serves as a preliminary decision-support mechanism for prioritizing detailed building assessments rather than a definitive capital investment recommendation.

## Power BI Dashboard

The final Power BI report integrates the analytical findings into six interactive report pages.

### 1. Executive Overview

Provides a consolidated view of building coverage, emissions, energy performance, and investment prioritization.

![Executive Overview](images/Executive%20Report.png)

### 2. Building Energy Performance

Evaluates energy use intensity distributions, building age relationships, property family comparisons, and performance segmentation.

![Building Energy Performance](images/Energy%20Performance%20R1.png)

### 3. Building GHG Emissions Analysis

Examines cumulative emissions concentration, emissions intensity across property families, and the highest-emitting buildings.

![GHG Emissions Analysis](images/GHG%20Emission%20Analysis%20R2.png)

### 4. Building Natural Gas Dependence

Evaluates natural gas consumption patterns, fuel dependence across building categories, and missing gas reporting information.

![Natural Gas Dependence](images/Natural%20gas%20dependence%20R3.png)

### 5. Building Reporting Coverage

Examines analytical eligibility, benchmarking coverage, reporting gaps, and exclusion reasons.

![Reporting Coverage](images/Reporting%20Coverage%20R4.png)

### 6. Building Investment Prioritization

Presents the weighted screening framework, priority building distribution, and comparisons between the screening population and the investment shortlist.

![Investment Prioritization](images/Investment%20Prioritization.png)

## Power BI Technical Implementation

- Integrated multiple processed datasets into a consolidated building-level analytical model.
- Established analytical and investment screening eligibility indicators.
- Developed dynamic DAX measures for energy performance, emissions, reporting coverage, and investment screening.
- Implemented cumulative emissions concentration analysis using a disconnected percentage-axis table and dynamic DAX calculations.
- Developed custom distribution intervals and categorical sorting logic.
- Applied conditional formatting to building performance heatmaps.
- Implemented interactive cross-filtering and context-sensitive KPI calculations.
- Published the final six-page report through Power BI Service for public interactive access.

## Strategic Recommendations

| Recommendation | Analytical Justification |
|---|---|
| Prioritize measured building performance | Building age alone has negligible explanatory power for energy use intensity. |
| Target major emissions contributors | The highest-emitting 10% of buildings account for nearly half of reported emissions. |
| Develop property-specific efficiency initiatives | Energy performance and emissions intensity differ across property categories. |
| Assess highly gas-dependent buildings | Natural gas dependence provides an initial indicator for electrification assessments. |
| Improve benchmarking coverage | Incomplete reporting limits the representativeness of analytical findings. |
| Conduct detailed assessments of shortlisted buildings | Multi-criteria screening identifies candidates for further technical and financial evaluation. |

## Repository Structure

```text
Chicago-Building-Energy-Analytics/
│
├── analysis/
│   ├── excel/
│   └── sas/
│
├── data/
│   ├── MASTER_3693.csv
│   ├── ANALYTICAL_2582.csv
│   ├── SCORED_2570.csv
│   └── SHORTLIST_top100.csv
│
├── documentation/
│
├── images/
│
├── knime/
│
├── power-bi/
│   └── Chicago_Building_Energy_Analytics.pbix
│
└── README.md
```

## Explore the Project

| Resource | Link |
|---|---|
| Live Power BI Report | [Launch Dashboard](https://app.powerbi.com/view?r=eyJrIjoiODA5NDI0YmYtOTk2OS00MDUyLTkzNWUtNWQ5MWZlZTU2NzJhIiwidCI6ImVhODczMzkwLThjMWMtNDIzMS1hNzk5LTZiNWEwMjM1YjJlNiIsImMiOjN9) |
| Power BI Report File | [Power BI](power-bi/) |
| KNIME ETL Workflow | [KNIME](knime/) |
| Processed Datasets | [Data](data/) |
| Excel and SAS Analysis | [Analysis](analysis/) |
| Dashboard Screenshots | [Images](images/) |
| Supporting Documentation | [Documentation](documentation/) |

## Analytical Limitations

- The analysis is based on a single benchmarking year and does not establish causal relationships.
- Incomplete reporting may introduce selection bias.
- Property categories differ in operational requirements, limiting direct comparisons of absolute energy consumption.
- Missing natural gas values were excluded from the natural gas dependence analysis but retained as zero-coded values in the original investment screening methodology.
- Investment screening weights reflect analytical judgement and have not been optimized against realized investment outcomes.
- The screening framework does not incorporate retrofit costs, engineering feasibility, financial returns, or projected emissions savings.
- The identified buildings require further technical and financial assessments before investment decisions are made.

## Project Team and Academic Context

This project was developed as part of UBUS 660 — Data-Driven Business Decision Analysis at Northern Illinois University.

**Team: Big Data Energy**

- Akshata Pai
- Rochna Trivedi
- Tanvi Aggarwal
- Sree Lakshmi Vijayan

The project combines collaborative data preparation, statistical analysis, energy benchmarking research, and investment screening.

The Power BI report was developed by Akshata Pai as a portfolio extension of the team's analytical work, demonstrating business intelligence development, analytical data modelling, DAX calculations, interactive reporting, and business decision support.

## Author

**Akshata Pai**

Business Intelligence | Data Analytics | Statistical Modelling | Data Visualization

[GitHub Profile](https://github.com/akspai2904)

---

*Transforming building-level energy data into actionable insights for sustainable investment decisions.*
