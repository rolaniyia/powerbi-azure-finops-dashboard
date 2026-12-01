# Management insights and recommendations
## Executive summary
The synthetic five-day dataset (1–5 November 2026) records £835 against a departmental budget of £1,100, leaving £265 of budget headroom. This is not realised savings or proof of full-month performance.

| Department | Budget | Actual | Variance (actual less budget) | Utilisation |
|---|---:|---:|---:|---:|
| Finance | £300 | £250 | -£50 | 83.33% |
| HR | £100 | £65 | -£35 | 65.00% |
| Technology | £700 | £520 | -£180 | 74.29% |
| Total | £1,100 | £835 | -£265 | 75.91% |

Technology accounts for 62.28% of spend; Finance has the highest budget utilisation. Virtual Machines (£400) and Database (£230) account for 75.45% combined. Production costs £635 and Development £200. Daily costs are £165, £215, £145, £170 and £140; the peak is 2 November. Five observations do not establish a persistent anomaly.

## Proposed action register
| Priority | Action | Proposed owner | Validation |
|---|---|---|---|
| High | Review VM sizing and runtime | Compute team | CPU, memory, operating hours and workload requirements |
| High | Investigate development schedules | DevOps | Approved uptime requirements and eligible idle hours |
| High | Review database tiers | Database team | Performance and capacity telemetry |
| Medium | Review backup retention | Platform and risk teams | Recovery objectives and retention obligations |
| High | Review budget pressure and tagging | FinOps and Finance | Departmental ownership, forecast and allocation coverage |

These are proposed investigations, not implemented changes. Establish a baseline, obtain technical approval, track actions and validate realised savings before reporting them.
