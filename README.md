# Automated Fraud Analytics & Reporting Pipeline

**Python | SQL | Matplotlib | Prefect | AWS RDS | Workflow Automation**

## Project Overview

This project focuses on automating fraud data analysis and reporting to reduce repetitive manual work and improve the consistency of analytical outputs.

Using Python and SQL, fraud-related data is retrieved from a MySQL database, analysed and transformed into meaningful visualisations. Prefect is used to orchestrate the analytics workflow and automate the generation of reports.

## Business Objectives

- Identify fraud patterns across different transaction characteristics.
- Understand potential fraud risk factors through data analysis.
- Communicate analytical findings through clear visualisations.
- Reduce repetitive manual reporting tasks.
- Develop a repeatable and automated analytics workflow.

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

## Analytical Workflow

The pipeline follows a structured workflow:

1. Establish a connection to the MySQL database.
2. Execute SQL queries to retrieve fraud analytics results.
3. Process and validate the retrieved data.
4. Generate fraud visualisations using Matplotlib.
5. Orchestrate the analytics and visualisation tasks using Prefect.
6. Monitor workflow execution and verify the generated outputs.

## Fraud Analytics & Visualisations

### 1. Fraud Analysis by Payment Method

![Fraud by Payment Method](screenshots/fraud_by_payment_method.png)

This analysis compares fraud rates across different payment methods to identify transaction categories that may require closer monitoring.

Both fraud rates and transaction volumes are considered to provide a more meaningful comparison.

### 2. Fraud Analysis by Order Value

![Fraud by Order Value](screenshots/fraud_by_order_value.png)

This analysis examines the relationship between transaction value and fraud occurrence.

The findings can support further investigation into transaction value ranges that may be associated with higher fraud risk.

### 3. Monthly Fraud Trends

![Monthly Fraud Trends](screenshots/monthly_fraud_trends.png)

This analysis explores how fraud rates change over time.

Partial months are identified using the available transaction dates to avoid misleading comparisons between complete and incomplete reporting periods.

## Workflow Automation

![Prefect Workflow](screenshots/prefect_flow.png)

Prefect was used to automate the fraud analytics and visualisation workflow through two dependent tasks:

1. Run Fraud Analytics Queries
2. Generate Fraud Visualisations

The pipeline ensures that the analytics task is completed before the visualisation task begins.

### Execution Results

- **Pipeline status:** Completed
- **Execution duration:** 1 minute 6 seconds
- **Total tasks:** 2
- **Successful tasks:** 2

The successful execution demonstrates the ability to automate a multi-step analytics workflow, reducing manual intervention and improving reporting consistency.

## Business Value

- Reduces repetitive manual reporting work.
- Improves consistency in analytical outputs.
- Supports repeatable fraud monitoring.
- Enables easier identification of potential fraud patterns.
- Provides a foundation for future reporting automation.

## Individual Contributions

This project was completed as part of an academic Agile MLOps assignment. My individual contributions focused on:

- Developing three SQL-based fraud analytics queries.
- Retrieving and processing data using Python.
- Creating three fraud visualisations using Matplotlib.
- Developing a Prefect workflow to automate analytics and visualisation generation.
- Testing database connectivity and pipeline execution.
- Documenting analytical findings and workflow implementation.

## Project Limitations

The analysis identifies potential fraud patterns but does not establish causation.

Additional investigation and business context would be required before implementing fraud prevention strategies.

The workflow automates analytics execution and chart generation. Further development could include scheduled execution, automated notifications and integration with business intelligence dashboards.

## Data Availability

The original datasets, database credentials, connection details and group project source code are not included in this repository as a precaution regarding data confidentiality and academic requirements.

This portfolio focuses on my individual contributions, analytical methodology, visualisations and workflow automation.

## Personal Reflection

Through this project, I gained a better understanding of how data analytics and automation can work together to improve business processes.

I particularly enjoyed transforming database records into meaningful visualisations and developing a workflow that automates the generation of analytical results.

This experience strengthened my interest in business intelligence, data analytics and process automation.

## Author

**Lo Xin Yi**

Diploma in Applied AI & Analytics  
Singapore Polytechnic

[LinkedIn](https://linkedin.com/in/loxinyi) | [GitHub](https://github.com/loxinyi)
