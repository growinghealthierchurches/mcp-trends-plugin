---
name: ghc-church-health
description: "Assess a church's health over the past year (52 weeks) from GHC Trends data: new people, connection into groups, serving and membership, speed of integration and loss. Use for a church health assessment."
---
<!-- Created: 2026-12-17 00:55 (Australia/Brisbane). Revised: 2026-12-17 12:40. Mirrors the assess_church_health prompt in the GHC Trends MCP server. Description quoted 2026-12-17 18:30. Renamed with ghc- prefix 2026-12-17 22:55. Revised 2026-12-31 23:13 (Australia/Brisbane): analyst notes, key measures tool and lifecycle phase.  Revised: 2027-01-01 11:13 (indicator wording, 1.3.0). -->

# Assess church health

Needs the GHC Trends connector. Inputs from the user: optionally a church (if none is given, call get_churches_manifest: if it lists exactly one church use it and name it in your answer, and if it lists several ask which; if given a name, look the code up there) and an optional end date (any day, YYYY-MM-DD). Default end date: today.

## Dates
The data is weekly; week_date is the Sunday. The year is the 364 days ending on the end date: start = end minus 363 days. The previous year for comparison is the 364 days ending the day before that start. Work the dates out carefully, ignore timezones, and state the dates you used.

## Ground rules
- Call get_churches_manifest first; confirm the church and note its last data date. If the period runs past it, say so and use the weeks that exist. A week later than the last data date does not exist yet; do not treat it as zero. The last data date can be a coming Sunday, for the week in progress; a week dated after the period's end date is not included, so say so if it applies.
- Use get_church_metrics_statistics with a metric_regex to see which metrics exist before fetching weekly values with get_church_metrics_data. Do not call get_metrics_manifest unfiltered.
- Missing weeks are not zero. Say how many weeks had data.
- Apply the analyst notes in the GHC Trends server instructions (seasons, data cautions, facets, style).
- State the church, the metric names, the weeks used and the last data date in the answer.

## Task
Assess church health for the past year, focusing on how new people arrive and connect.

Compare a facet (Fresh, Fresher, Freshest, Recent) with the same facet of People to get the share of that group who reached a step.

Gather (skip any metric that does not exist for this church, and say so):
- Attendance base: average Service Attendance, and adult and student attendance (Service Attendance minus Service Attendance Children where Children is recorded; say which was used). Use adult and student attendance as the denominator for the groups, serving and professions ratios.
- Reach: sum People - Added over the year (new people recorded), against average attendance (ratio of new people to average attendance). Note spikes: report the median week as well as the total. Also sum People Professed (professions of faith, the substitute for baptisms; it may be recorded only in weeks with an event, so say how many weeks had data and the last week recorded).
- Connection now: Members (people tagged as connected) first, then Group People and Volunteers (count people, not roles), for the Fresh, Fresher, Freshest and Recent facets, each as a share of the matching People facet, compared with the share for all people. Groups and serving as shares of adult and student attendance.
- Speed: for People - Added, People Members - Added, Group People - Added and Serving - Added, sum N, Weeks and Weeks Squared over the same weeks, for those that have the Weeks series. Mean weeks = sum(Weeks) / sum(N). Variance = sum(Weeks Squared) / sum(N) - mean squared.
- Loss: members lost over the year: sum Members - Lost if it exists; otherwise derive it as the sum of People Members - Added minus the change in Members, and say it is derived. Attrition is members lost divided by average Members. Do not use People - Archived as attrition: it includes clean-up and people who only attended once.
- Pathway: Category stage counts (latest value); say that category names vary by church. Where Service Seating Capacity exists (it starts in 2026), average attendance of the busiest service divided by seats; say which service and the weeks used.
- Contact: Contactable and Contactable Recent as a share of People and People Recent.
- Only if the church records individual attendance: People - First Visit, Second Visit and THird Visit (spelled that way) with their Weeks series, Service Regularity Fresh, and Service Counts (Weeks Attended: 1-4) Fresh.

## Report
A short table of each indicator with its value and the weeks used, then what looks strong, what looks weak and what cannot be assessed from Trends. If the reference-source tools (list_reference_sources, get_reference_source) or resources are available, check them for figures and attribute each to its true source, as a rough indicator of direction and not a pass mark; otherwise do not quote figures. Then call list_key_metrics for key measures the list above does not cover, and say which phase of the Unstuck lifecycle the pattern suggests. End with the other data that would be needed (for example how many first-time guests returned, contact-capture rate, follow-up timing, exit reasons).
