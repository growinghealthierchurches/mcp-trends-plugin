---
name: ghc-service-attendance
description: "Analyse a church's service attendance over the past quarter (13 weeks) against the quarter before, using the GHC Trends connector. Use when asked for an attendance analysis or trend."
---
<!-- Created: 2026-12-17 00:55 (Australia/Brisbane). Revised: 2026-12-17 12:40. Mirrors the analyse_service_attendance prompt in the GHC Trends MCP server. Description quoted 2026-12-17 18:30. Renamed with ghc- prefix 2026-12-17 22:55. Revised 2026-12-31 23:13 (Australia/Brisbane): analyst notes, key measures tool and lifecycle phase. -->

# Analyse service attendance

Needs the GHC Trends connector. Inputs from the user: optionally a church (if none is given, call get_churches_manifest: if it lists exactly one church use it and name it in your answer, and if it lists several ask which; if given a name, look the code up there) and an optional end date (any day, YYYY-MM-DD, for example the end of a month). Default end date: today.

## Dates
The data is weekly; week_date is the Sunday. A period of 13 weeks is the 91 days ending on the end date: start = end minus 90 days. The previous quarter is the 91 days ending the day before that start. Work the dates out carefully, ignore timezones, and state the dates you used.

## Ground rules
- Call get_churches_manifest first; confirm the church and note its last data date. If the period runs past it, say so and use the weeks that exist. A week later than the last data date does not exist yet; do not treat it as zero. The last data date can be a coming Sunday, for the week in progress; a week dated after the period's end date is not included, so say so if it applies.
- Use get_church_metrics_statistics with a metric_regex to see which metrics exist before fetching weekly values with get_church_metrics_data. Do not call get_metrics_manifest unfiltered.
- Missing weeks are not zero. Say how many weeks had data.
- Apply the analyst notes in the GHC Trends server instructions (seasons, data cautions, facets, style).
- State the church, the metric names, the weeks used and the last data date in the answer.

## Task
1. Fetch ^Service Attendance( Adults| Children| Guests)?$ for the quarter and for the previous quarter. Add the per-service series (metric_regex ^Service Attendance.* - ) only if the totals leave a question.
2. Report for the quarter: average, lowest and highest week, and the trend (rising, flat or falling), then the change against the previous quarter in people and in percent.
3. Split adults and children, and say what share of attendance is guests (a headcount, not unique people).
4. Show which services drive any change, if per-service data exists.
5. Name unusual weeks (the seasonal spikes and dips in the analyst notes, and one-off events) and say how the averages change without them, rather than hiding them in the average.
6. End with two or three observations and the data that would be needed to explain them.
