---
name: ghc-monthly-data-check
description: "Check a church's latest complete month of GHC Trends data for data-quality problems, emerging trends and situations to watch, against its lifecycle phase. Use for a monthly check or when asked if anything looks unusual."
---
<!-- Created: 2026-12-31 23:13 (Australia/Brisbane). Mirrors the monthly_data_check prompt in the GHC Trends MCP server.  Revised: 2027-01-01 11:13 (indicator wording, 1.3.0). -->

# Monthly data check

Needs the GHC Trends connector. Inputs from the user: optionally a church (if none is given, call get_churches_manifest: if it lists exactly one church use it and name it in your answer, and if it lists several ask which; if given a name, look the code up there) and an optional as-at date (any day, YYYY-MM-DD). Default: today.

## Periods
The data is weekly; week_date is the Sunday. The month is the latest complete calendar month on or before the as-at date (if the as-at date is the last day of a month, that month). Context: the three months before it, and the same month a year earlier. Work the dates out carefully, ignore timezones, and state them.

## Task
Check the month for data quality or consistency problems, new emerging trends and situations to watch, among the measures that matter to the church's lifecycle phase. Apply the analyst notes in the GHC Trends server instructions.
- Data quality: data that was supplied before and is now missing, and data that has changed sharply while related data has not.
- Emerging trends: early signs of change in two or more related measures.
- Situations to watch: anomalies that, if they continued, might move the church away from Sustained Health.
- Concentrate on the latest month more than on longer trends, and allow for seasonal effects.

## Method
1. Confirm the church and its last data date with get_churches_manifest. If the month is incomplete in the data, say so.
2. Call list_key_metrics. Skip finance measures. Check the metrics each measure uses exist with get_church_metrics_statistics (a metric_regex), then fetch their weekly values with get_church_metrics_data from the start of the same month a year earlier to the end of the month. Do not call get_metrics_manifest unfiltered. Aggregate each measure by month using its aggregation rule. A missing week is not zero; say how many weeks each month uses.
3. Quote no figures from memory. Use the reference sources only for lifecycle descriptions, and attribute them.

## Answer
Plain text, for church staff to share with unpaid leaders, in measured language and without hype:
- Summary: the material and significant changes, anomalies or situations to watch in the latest month.
- Details: the most important issues (up to three), each with its numbers, the weeks used and what it may mean for ministry.
- Recommendations: a short list of actions to improve data quality or to confirm or address the emerging trends.
State the church, the month and the last data date. If lifecycle phases were used, acknowledge the Unstuck Group, and say the analysis is based on data from the church management system.
