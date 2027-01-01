---
name: ghc-visitor-report
description: "Write a short report on how well a church welcomes and integrates new people from GHC Trends data: overall health, trend against last quarter and the same quarter last year, and three actions."
---
<!-- Created: 2026-12-17 00:55 (Australia/Brisbane). Revised: 2026-12-17 12:40. Mirrors the visitor_integration_report prompt in the GHC Trends MCP server. Description quoted 2026-12-17 18:30. Renamed with ghc- prefix 2026-12-17 22:55. Revised 2026-12-31 23:13 (Australia/Brisbane): analyst notes, key measures tool and lifecycle phase. Visit counts optional 2026-12-31 23:57.  Revised: 2027-01-01 11:13 (indicator wording, 1.3.0). -->

# Visitor and integration report

Needs the GHC Trends connector. Inputs from the user: optionally a church (if none is given, call get_churches_manifest: if it lists exactly one church use it and name it in your answer, and if it lists several ask which; if given a name, look the code up there) and an optional as-at date (any day, YYYY-MM-DD, for example the end of a month). Default: today.

## Periods
The data is weekly; week_date is the Sunday. Each quarter is 13 weekly values, the 91 days ending on its end date. Work the dates out carefully, ignore timezones, and state them.
- This quarter: the 91 days ending on the as-at date (start = end minus 90 days).
- Last quarter: the 91 days ending the day before this quarter starts.
- Same quarter last year: the 91 days ending 364 days before the as-at date.
- Year: the 364 days ending on the as-at date (start = end minus 363 days).

## Task
Write a short report on the health of the church's visitor, welcoming and integration activity, with an overall verdict, the trend against last quarter and the same quarter last year, and three actions.

## Ground rules
- Confirm the church and its last data date with get_churches_manifest. If the church stopped before the as-at date, say so and use the weeks that exist. The last data date can be a coming Sunday, for the week in progress; a week dated after the as-at date is not included, so say so if it applies.
- Weeks are Sundays; a missing week is not zero. Say how many weeks had data for each flow series.
- If get_church_metrics_statistics returns no rows, use get_church_metrics_data and work out the figures from the weekly values; say so in the data notes.
- Do not call get_metrics_manifest unfiltered. Check a metric exists before relying on it, and say when one is missing.
- Snapshots (People, Members, Group People, Volunteers and their Fresh facets) use the median of the weeks, because a few weeks can spike. Flows (People - Added, Members - Added, Group People - Added, Serving - Added, Members - Lost) are summed over the weeks recorded. Service Attendance is an average of the weekly headcounts.
- Facets may start only in 2026, so a year-ago figure may not exist; say so. Apply the analyst notes in the GHC Trends server instructions (seasons, data cautions, facets, style).
- Quote no figures from memory. Compare with reference documents only if the reference tools (list_reference_sources, get_reference_source) or resources are available, and attribute each figure to its true source as a rough indicator and not a pass mark.

## Gather, for each of the three quarters
- Service Attendance, Service Attendance Adults and Service Attendance Children (averages).
- People - Added (sum) and its ratio to average attendance.
- Members - Added and Members - Lost (sums), or People Members - Added if Members - Added is missing; Members (median).
- Group People - Added and Serving - Added (sums); Group People and Volunteers (medians) as shares of average attendance.
- People Freshest, Members Freshest, Group People Freshest and Volunteers Freshest (medians): the number and the shares of People Freshest.

Also, for the year: People - Added (sum), Members - Lost and Members - Added (sums), and Members at the start and end.

Include People - First Visit, Second Visit and THird Visit (spelled that way), with their Weeks series, only if the church has them (many do not record individual attendance); otherwise rely on People - Added and the Recent and Freshest facets.

Do not use Service Attendance Guests unless it is recorded consistently (it is a headcount, not unique people); if it is only 1 to 5 a week, say so and leave it out.

## Report, in this order and kept short
1. Overall health: a two or three sentence verdict with the key numbers (attendance trend, people added, connection of newcomers).
2. A table: measure, this quarter, last quarter, same quarter last year, trend. Group the rows as New people, Connection, People added in the past 12 months still on the books (Freshest), and The base.
3. Three actions to move towards sustained health. Each: the problem with its numbers, what to do, and which metrics to watch.
4. Data notes: the periods, the church code and last data date, weeks recorded, anything missing or not reconciling, and what was worked out by hand.

Keep it to one page. Make a document if the client can; otherwise reply in the conversation.
