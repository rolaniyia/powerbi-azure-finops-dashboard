# Data dictionary
Source: synthetic records transcribed from the supplied Power BI Data view screenshots. Currency: GBP. Cost period: 1–5 November 2026. Budget period is unspecified.

| Table | Field | Type | Definition |
|---|---|---|---|
| CloudCosts | Date | Date | Consumption date |
| CloudCosts | Department | Text | Finance, HR or Technology |
| CloudCosts | Service | Text | Virtual Machines, Storage, Database or Backup |
| CloudCosts | Environment | Text | Production or Development |
| CloudCosts | Cost | Decimal | Simulated expenditure in GBP |
| DepartmentBudget | Department | Text | Unique department key |
| DepartmentBudget | Budget | Decimal | Approved illustrative budget in GBP |

CloudCosts contains ten cost records; DepartmentBudget contains three department records. In the report the cost table is named `Cloud cost`. The workbook uses `CloudCosts` as its worksheet name. No resource IDs, usage quantities, billing account IDs or utilisation metrics are present. The dataset does not support resource-level savings validation.
