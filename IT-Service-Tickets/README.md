# IT Service Ticket Dashboard | Power BI

**Where should a service manager focus first?** In the 2023 sample, escalations had the lowest on-time resolution rate (19.2%). Calls accounted for the largest number of tickets outside target (1,116). The priority depends on whether the team wants to improve its weakest service level or reduce the number of late tickets.

![2023 Power BI dashboard comparing calls, chats, emails and escalations](dashboard.webp)

[Download the Power BI report](IT-Service-Tickets.pbix) and open it in Power BI Desktop. Use the year filter to compare volumes, quarterly patterns, resolution times and the top five issue categories.

## How often did each group meet its target?

Each interaction type has a different service-level agreement (SLA). I divided the count resolved within target by the total for that group and subtracted the on-time count from the total to calculate the number outside target.

| Type | Target | Total | Within target | On time | Outside target |
|---|---:|---:|---:|---:|---:|
| Calls | 5 days | 9,362 | 8,246 | 88.1% | 1,116 |
| Chats | 3 days | 3,067 | 2,869 | 93.5% | 198 |
| Emails | 5 days | 6,191 | 5,405 | 87.3% | 786 |
| Escalations | 7 days | 464 | 89 | 19.2% | 375 |

## What I would investigate next

- **Escalations.** Volume fell 5.9% year over year, yet only 89 of 464 met the seven-day target. Compare time waiting for assignment with time spent resolving the issue to identify where delays occur.
- **Calls.** A one-percentage-point improvement at the same volume would mean about 94 more calls resolved on time. Break down late calls by category before choosing a process to change. Account questions led overall volume, but the chart does not show which category had the most delays.
- **Chats.** Chats had the shortest target and the highest on-time rate. Compare similar issues across channels before recommending a shift to chat.

## Data and refresh

[Download the related mock dataset](tickets.zip) (CSV, 548,746 rows). The 2023 CSV contains 47,360 calls compared with 9,362 in the dashboard. The other three totals also differ. Use this file for separate practice. It has not been verified as the source for the report.

The PBIX contains an embedded data model. Open it with the saved data. The original refresh source has not been verified, so refreshing may require reconnecting to the original file.

## Build and attribution

I built this report following a tutorial by **Injae Park**, using synthetic data generated with **ChatGPT**. The report uses Power BI measures for prior-year comparisons, average resolution time, dynamic subtitles and conditional formatting. The percentages and recommendations above are based on the displayed 2023 counts. This is a practice project using simulated service activity.
