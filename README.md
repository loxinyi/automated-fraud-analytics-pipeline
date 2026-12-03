# Automated Fraud Analytics & Reporting Pipeline

**Python | SQL | Matplotlib | Prefect | AWS RDS | Workflow Automation**

## Project Overview

This project focuses on automating fraud data analysis and reporting to support Trust & Safety stakeholders in identifying potential fraud risks.

Using Python and SQL, approximately 950,000 order records were analysed to identify fraud patterns across payment methods, transaction values and monthly trends.

Prefect was used to automate the analytics and visualisation workflow, reducing repetitive manual tasks and improving reporting consistency.

## Business Objectives

- Identify payment methods associated with higher fraud rates.
- Evaluate fraud patterns across different order-value ranges.
- Monitor changes in fraud rates over time.
- Support risk-based decision-making through data visualisation.
- Automate repetitive analytics and reporting processes.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data processing and analysis |
| SQL | Data extraction and aggregation |
| Pandas | Data manipulation |
| Matplotlib | Data visualisation |
| Prefect | Workflow orchestration and automation |
| MySQL | Relational database |
| AWS RDS | Cloud database hosting |
| GitHub | Version control and collaboration |

## Project Highlights

| Metric | Result |
|---|---:|
| Order records analysed | 949,874 |
| SQL analytics queries | 3 |
| Automated visualisations | 3 |
| Prefect tasks | 2 |
| Demonstrated pipeline execution time | 1 minute 6 seconds |
| Pipeline execution status | Completed |

## Fraud Analytics & Key Findings

### 1. Fraud Analysis by Payment Method

![Fraud by Payment Method](screenshots/fraud_by_payment_method.png)

**Business Question:** Which payment methods are associated with higher fraud rates?

| Payment Method | Fraud Rate | Fraud Orders |
|---|---:|---:|
| JazzCash Wallet | 48.90% | 1,227 |
| Antfinancial Bkash | 25.98% | 4,647 |
| Payment on Delivery | 16.08% | 50,267 |
| Online Banking | 3.99% | 4,991 |

**Key Insights**

- JazzCash Wallet recorded the highest observed fraud rate at 48.90%.
- Payment on Delivery recorded the largest number of fraudulent orders despite having a lower fraud rate.
- Payment methods with small sample sizes should be interpreted carefully.

**Business Recommendation:** Prioritise fraud monitoring based on both fraud rates and transaction volumes, rather than fraud rates alone.

### 2. Fraud Analysis by Order Value

![Fraud by Order Value](screenshots/fraud_by_order_value.png)

**Business Question:** How does fraud risk differ across transaction value ranges?

| Order Value Range | Fraud Rate |
|---|---:|
| Below 2 | 14.63% |
| 2–4.99 | 11.10% |
| 5–9.99 | 8.97% |
| 10–19.99 | 10.72% |
| 20–49.99 | 18.26% |
| 50 and above | 46.04% |

**Key Insights**

- Orders valued at 50 and above recorded the highest observed fraud rate of 46.04%.
- Orders valued between 20 and 49.99 also demonstrated an elevated fraud rate.
- Lower-value transactions can still contribute significantly to overall fraud volume.

**Business Recommendation:** Consider additional verification for higher-risk transaction categories while balancing the workload of manual reviewers.

### 3. Monthly Fraud Trends

![Monthly Fraud Trends](screenshots/monthly_fraud_trends.png)

**Business Question:** How has the fraud rate changed over time?

**Key Insights**

- The fraud rate increased from 9.84% in December 2022 to 12.61% in April 2023.
- This represents an increase of 2.77 percentage points.
- March 2023 recorded the highest complete-month fraud rate at 12.73%.

Potentially incomplete reporting months were identified dynamically using the first and last observed transaction dates. These months were excluded from complete-month comparisons to avoid misleading conclusions.

**Business Recommendation:** Monitor changes in fraud rates regularly and investigate periods with increasing fraud activity.

## Workflow Architecture

```mermaid
flowchart TD
    A[AWS RDS MySQL Database] --> B[Python and SQL Analytics]
    B --> C[Generate Three CSV Results]
    C --> D[Matplotlib Visualisations]
    D --> E[Generate Three PNG Charts]

    subgraph Prefect Workflow Automation
        B
        C
        D
        E
    end
```

## Workflow Automation

![Prefect Workflow](screenshots/prefect_flow.png)

The Prefect workflow consists of two dependent tasks:

| Task | Description |
|---|---|
| Run Fraud Analytics Queries | Connects to AWS RDS, executes three SQL queries and refreshes the CSV results. |
| Generate Fraud Visualisations | Reads the refreshed CSV files and generates three analytical charts. |

An explicit Prefect task dependency (`wait_for`) ensures that the visualisation task only begins after the analytics task completes successfully.

This prevents charts from being generated using outdated query results.

### Pipeline Execution Results

- **Status:** Completed
- **Execution duration:** 1 minute 6 seconds
- **Total tasks:** 2
- **Successful tasks:** 2
- **Generated outputs:** Three CSV files and three PNG charts

The workflow can be rerun whenever updated data becomes available.

## Business Value

- Reduces repetitive manual analytics and reporting tasks.
- Improves consistency in generated analytical outputs.
- Supports repeatable fraud monitoring.
- Helps stakeholders identify potential fraud risks.
- Provides a foundation for future automated reporting solutions.

## Individual Contributions

This project was completed as part of an academic Agile MLOps assignment.

My individual contributions included:

- Developing three SQL-based business analytics queries.
- Connecting Python to a cloud-hosted MySQL database.
- Processing and validating analytical results.
- Creating three fraud visualisations using Matplotlib.
- Developing a Prefect workflow with explicit task dependencies.
- Testing database connectivity and successful pipeline execution.
- Documenting business insights and recommendations.

## Project Limitations & Future Improvements

The findings describe observed fraud patterns and do not establish causation.

The Prefect workflow runs locally while retrieving data from a cloud-hosted database.

Potential future improvements include:

- Scheduled pipeline execution.
- Automated fraud threshold alerts.
- Integration with Tableau or Power BI dashboards.
- Automated report distribution.
- Additional data quality validation.

## Data Availability

The original datasets, database credentials, connection details and group project source code are not included in this repository as a precaution regarding data confidentiality and academic requirements.

This portfolio focuses on my individual contributions, analytical methodology, aggregated findings and workflow automation.

## Personal Reflection

This project helped me understand how data analytics and automation can work together to improve business processes.

I particularly enjoyed identifying meaningful patterns from transaction data and translating them into visualisations that could support business decisions.

Developing the Prefect pipeline also allowed me to explore how repetitive analytical tasks could be automated, making the reporting process more efficient and consistent.

## Author

**Lo Xin Yi**

Diploma in Applied AI & Analytics  
Singapore Polytechnic

[LinkedIn](https://linkedin.com/in/loxinyi) | [GitHub](https://github.com/loxinyi)
