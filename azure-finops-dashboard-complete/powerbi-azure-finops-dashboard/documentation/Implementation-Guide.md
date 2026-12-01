# Implementation and reproduction guide
1. Open Power BI Desktop and choose Home > Get data > Excel workbook. Select `data/Azure_FinOps_Cost_Data.xlsx`.
2. Select both worksheets. In Transform data, check headers, blanks and data types: Date, text dimensions and fixed decimal or decimal monetary fields. Rename CloudCosts to `Cloud cost` to match the documented DAX.
3. Close & Apply. In Model view create or verify an active one-to-many relationship from DepartmentBudget[Department] to 'Cloud cost'[Department], single direction. Do not import a duplicate budget table if one already exists.
4. Create the six measures in [DAX-Measures.md](DAX-Measures.md). Format currency and percentages.
5. Build four KPI cards: total cost, budget, variance and utilisation. Add a department bar chart, service donut, daily line chart and environment/service column chart using Total Cloud Cost.
6. Add department, service, environment and date slicers. Use DepartmentBudget[Department] for the department slicer. For service, environment and date filters, disable interactions with budget comparison cards or clearly label their scope; no matching granular budgets exist.
7. Create a separate departmental financial report with DepartmentBudget[Department], Total Budget, Total Cloud Cost, Budget Variance and Budget Utilisation %. Reconcile to the management insights table.
8. Test each department, reset filters, and check £835 actual, £1,100 budget and 75.91% utilisation. Verify daily dates are in November 2026.
9. Save the report as `dashboard/Azure_FinOps_Dashboard.pbix`. If reopening an existing PBIX, update its Excel source path through Power Query data source settings as needed.
10. Capture Model view and final report screenshots. Review source paths and embedded data before uploading.

This guide describes reproducible steps; the saved model and slicer interactions have not been independently inspected.
