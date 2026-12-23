# FP&A Executive Planning & Performance Model

An end-to-end corporate-style Financial Planning & Analysis (FP&A) project built using synthetic financial data. This project demonstrates a complete financial planning workflow, from raw budget-vs-actual records to executive reporting and business decision support.

The workflow covers data validation, monthly P&L reporting, department variance analysis, driver-based forecasting, scenario planning, headcount and cash modeling, illustrative DCF analysis, and executive reporting.

All financial data used in this project is synthetic and created for demonstration purposes.

**Quick Access**

- [Executive Report (PDF)](outputs/FPA_Executive_Report.pdf)
- [Excel Financial Model](excel/FPnA_Corporate_Planning_Model.xlsx)
- [GitHub Repository](https://github.com/bytemaster2000/Financial-Planning-Analysis-Dashboard)

---

## Project Overview

Leadership needs a repeatable monthly process to understand whether business performance is tracking against financial plans and where corrective action is required.

This project simulates that process by combining financial data validation, P&L reporting, budget-versus-actual analysis, variance identification, forecasting, scenario modeling, and management reporting.

The objective is to transform raw financial data into meaningful insights that support better business decisions.

## Business Questions Answered

- Are revenue, gross margin, OpEx, operating profit, and cash tracking to plan?
- Which departments and accounts are driving material variances?
- Which unfavorable variances require management attention?
- How do changes in revenue growth, COGS, payroll, software, and travel assumptions affect forecasts?
- What is the FY2026 base, upside, and downside outlook?
- Is planned headcount financially sustainable?
- Does the business maintain adequate liquidity?
- Can executive KPIs be traced to documented definitions and data sources?

## End-to-End FP&A Workflow

**Source Data → Validation → Monthly P&L → KPI Scorecard → Variance Analysis → Management Commentary → Forecast Bridge → Rolling Forecast → Scenario & Sensitivity Analysis → Headcount Plan → Cash Forecast → Executive Dashboard → Governance & Controls**

## Key Deliverables

| Deliverable | Description |
|---|---|
| Excel Financial Model | Financial planning, reporting, forecasting, and scenario analysis |
| Executive PDF Report | Consolidated financial insights and executive reporting |
| SQL Reporting | KPI calculations, variance analysis, and management reporting |
| Power BI Handoff Pack | DAX measures, dashboard blueprint, and data model specifications |
| Python Scripts | Data validation and financial management analysis |

**Main Excel File:** `excel/FPnA_Corporate_Planning_Model.xlsx`

## Core Financial KPIs

- Revenue
- Gross Profit
- Gross Margin %
- Total Operating Expenses
- Operating Profit
- Operating Margin %
- Budget vs Actual Variance ($)
- Budget vs Actual Variance (%)
- Department OpEx Variance (%)
- Material Variance Status
- FY2026 Forecast Revenue
- FY2026 Forecast Operating Profit
- Headcount and Payroll
- Free Cash Flow
- Ending Cash
- Liquidity Status

## Methodology

### Data Structure

The dataset follows one row per `Month × Department × Account`.

- 420 records
- 12 months
- 5 departments
- 7 accounts

### Data Validation Rules

- No duplicate Month-Department-Account combinations.
- No missing Month, Department, or Account values.
- Budget and Actual values must be numeric.
- Variance and Variance % are recalculated rather than manually entered.
- All 12 fiscal months must be present for every department/account combination.
- Only approved departments and accounts are included.
- Revenue, COGS, and required OpEx categories must be present every month.
- Dashboard totals must reconcile with the Excel P&L.

### Monthly Financial Close Process

1. Load and validate actual financial data.
2. Refresh the P&L and identify significant variances.
3. Update forecasts and financial assumptions.
4. Prepare management commentary and assign corrective actions.
5. Publish reports and archive the monthly version.

## Technical Stack

### Excel
Financial modeling, P&L reporting, assumptions, forecasting, scenario planning, variance analysis, DCF modeling, financial controls, and executive reporting.

### SQL
Corporate-style reporting schema with KPI calculations, variance analysis, rolling trends, and management reporting queries.

### Power BI / DAX
A BI handoff package containing:

- DAX measures
- Date table
- Data model specification
- Executive dashboard page blueprint
- Corporate dashboard theme
- Data refresh checklist
- Financial reconciliation process

### Python
Data validation and management analysis scripts demonstrating how financial data can be checked, processed, and prepared for recurring reporting.

## Corporate Controls Demonstrated

- Source-to-model reconciliation
- Data completeness checks
- Duplicate and null validation
- Material variance review
- Forecast assumption change log
- Dashboard-to-model reconciliation
- Version control
- Access-review concept
- Monthly reporting archive process

## Key Skills Demonstrated

1. Financial data validation and preparation.
2. Structured P&L development.
3. Budget vs Actual performance analysis.
4. Financial variance identification and explanation.
5. Driver-based financial forecasting.
6. Scenario and sensitivity analysis.
7. Headcount and payroll planning.
8. Cash flow and liquidity monitoring.
9. Executive reporting and management communication.
10. Financial governance and controls.

## Contributors

**Lakshmi Priya**

- GitHub: [@bytemaster2000](https://github.com/bytemaster2000)
- Repository: [FP&A Executive Dashboard](https://github.com/bytemaster2000/Financial-Planning-Analysis-Dashboard)


This project was developed collaboratively. Contributions and credit are acknowledged accordingly.

## About This Project

Built as a collaborative portfolio project to demonstrate an end-to-end Financial Planning & Analysis workflow, from raw financial data to executive-level decision support.

It reflects how a finance function can structure monthly reporting, analyze business performance, forecast future outcomes, and communicate actionable insights to leadership.

**Note:** All financial data used in this project is synthetic and created for demonstration purposes.