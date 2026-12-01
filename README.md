# Azure Cloud Financial Management & FinOps Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-DAX-F2C811) ![FinOps](https://img.shields.io/badge/FinOps-Cost_Analytics-0078D4)

## Overview
A practical Power BI portfolio project simulating enterprise Azure financial reporting using synthetic expenditure data. It demonstrates cost visibility, departmental showback, budget monitoring and executive financial insights.

![Executive dashboard](azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/screenshots/executive-dashboard.png)

## Business objectives
- Improve cloud cost transparency across departments, services and environments.
- Monitor expenditure against approved budgets and identify cost concentration.
- Support financial accountability and prioritise optimisation investigations.

## Tools and architecture
Microsoft Excel, Power BI Desktop, DAX, Power Query (reproduction workflow), GitHub and FinOps principles.

```mermaid
flowchart LR
 A[Excel cost and budget data] --> B[Power BI data preparation]
 B --> C[Data model]
 C --> D[DAX measures]
 D --> E[Executive dashboard]
 D --> F[Departmental report]
 E --> G[Management insights]
 F --> G
```

## Data and modelling
The reconstructed workbook contains ten simulated cost records dated 1–5 November 2026 and three departmental budget records. All amounts are GBP. The intended relationship is DepartmentBudget[Department] → AzureCostData[Department].

![Cloud cost data](azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/screenshots/cloud-cost-data.png)

![Departmental budget data](azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/screenshots/departmental-budget-data.png)

## Implementation
1. Prepare and import the Excel cost and budget worksheets.
2. Validate data types and establish the departmental relationship.
3. Create DAX measures for total cost, average daily cost, budget, variance, utilisation and remaining budget.
4. Build KPI cards and charts by department, service, date and environment.
5. Add interactive slicers and a separate departmental financial report.
6. Reconcile totals and document findings and limitations.

See the [implementation guide](azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/documentation/Implementation-Guide.md), [DAX measures](azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/documentation/DAX-Measures.md) and [data dictionary](azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/documentation/Data-Dictionary.md) for detailed reproduction steps.

## Financial performance
| Metric | Result |
|---|---:|
| Total cloud cost | £835 |
| Total budget | £1,100 |
| Budget variance (actual minus budget) | -£265 |
| Budget utilisation | 75.91% |
| Remaining budget | £265 |
| Average daily cost | £167 |

![Departmental financial report](azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/screenshots/departmental-cost-report.png)

| Department | Budget | Actual | Variance | Utilisation |
|---|---:|---:|---:|---:|
| Finance | £300 | £250 | -£50 | 83.33% |
| HR | £100 | £65 | -£35 | 65.00% |
| Technology | £700 | £520 | -£180 | 74.29% |
| Total | £1,100 | £835 | -£265 | 75.91% |

## Cost drivers
| Service | Cost | Share |
|---|---:|---:|
| Virtual Machines | £400 | 47.90% |
| Database | £230 | 27.54% |
| Backup | £130 | 15.57% |
| Storage | £75 | 8.98% |

Technology consumes 62.28% of total cost. Production accounts for £635 (76.05%) and Development £200 (23.95%). Peak daily spend is £215 on 2 November. Finance has the highest budget utilisation.

## Recommendations
Investigate VM sizing and development schedules, database tiers, backup retention and departmental ownership. Establish recurring cost reviews and track approved optimisation actions. See [management insights](azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/documentation/Management-Insights.md).

## FinOps alignment
The project primarily demonstrates the Inform phase: reporting, allocation and budget visibility. Optimise and Operate activities are proposed, not implemented in a live enterprise environment.

## Repository contents
- `azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/data/` — reconstructed Excel source workbook.
- `azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/dashboard/` — original Power BI report and opening instructions.
- `azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/screenshots/` — four supplied report and data screenshots.
- `azure-finops-dashboard-complete/powerbi-azure-finops-dashboard/documentation/` — DAX measures, management insights, data dictionary and implementation guide.

## How to reproduce
Download the repository, install Power BI Desktop and follow the implementation guide. Open the included PBIX and update the Excel source path if necessary. Refresh and reconcile the financial totals.

## Limitations and governance
Synthetic five-day data; budget period unspecified; no time-phased or service-level budgets; no shared-cost allocation, utilisation telemetry, automated refresh or validated savings. The £265 variance is the unspent budget, not verified savings.

## Future enhancements
Azure Cost Management exports, automated ingestion, dimensional modelling, monthly forecasts, tagging compliance, shared-cost allocation and FOCUS-compatible billing data.

## Author
Raphael Olaniyi — Cloud Platform & FinOps Engineer

[GitHub](https://github.com/rolaniyia) | [LinkedIn](https://www.linkedin.com/in/raphael-olaniyi/)
