# DAX financial measures
These are reproducible measure definitions from the lesson, using the table names visible in the screenshots. The original PBIX is included, but the exact saved expressions in its embedded model have not been independently inspected.

```dax
Total Cloud Cost = SUM('Cloud cost'[Cost])
```
```dax
Average Daily cost = AVERAGEX(VALUES('Cloud cost'[Date]), [Total Cloud Cost])
```
```dax
Total Budget = SUM(DepartmentBudget[Budget])
```
```dax
Budget Variance = [Total Cloud Cost] - [Total Budget]
```
```dax
Budget Utilisation % = DIVIDE([Total Cloud Cost], [Total Budget], 0)
```
```dax
Remaining Budget = [Total Budget] - [Total Cloud Cost]
```

| Measure | Expected unfiltered result |
|---|---:|
| Total Cloud Cost | £835 |
| Average Daily cost | £167 |
| Total Budget | £1,100 |
| Budget Variance | -£265 |
| Budget Utilisation % | 75.91% |
| Remaining Budget | £265 |

Format monetary measures as GBP and utilisation as percentage. Negative variance means favourable expenditure variance. Average daily cost counts dates with recorded consumption. For departmental comparisons use DepartmentBudget[Department] with an active one-to-many relationship to the cost table. Budgets are not time-phased or allocated by service or environment; avoid misleading filtered comparisons. Test each department and reset slicers to validate totals.
