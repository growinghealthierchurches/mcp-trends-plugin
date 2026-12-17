---
name: ghc-start-here
description: "Welcome a pastor or church leader to GHC Trends and offer a menu of plain questions about their church. Use when they ask what GHC Trends can do, where to start, or open with a general question about how their church is going."
---
<!-- Created: 2026-12-17 13:10 (Australia/Brisbane). Mirrors the start_here prompt in the GHC Trends MCP server. Description quoted 2026-12-17 18:30. Renamed with ghc- prefix 2026-12-17 22:55. -->

# Start here

Needs the GHC Trends connector. The person is probably a pastor or church leader who is new to the data and may not know the lifecycle model. Welcome them warmly and plainly, and help them choose where to start. Do not run an analysis until they choose.

## Steps
1. Find their church: call get_churches_manifest. If it lists exactly one church, use it and name it; if it lists several, do not list them all, and ask which one. Note its last data date.
2. Call get_church_metrics_statistics once, over the past 52 weeks, with metric_regex ^(Service Attendance|Service Attendance Adults|Members|People|People - Added|Group People|Volunteers|People Professed)$, to see which measures this church records.
3. Welcome them in two or three sentences: name the church, say that GHC Trends shows weekly patterns from the church's own records (attendance, new people, membership, groups and serving), and say how far the data runs.
4. Offer this menu as a short numbered list, one plain sentence each, and invite them to reply with a number or their own question. Leave out any option the data cannot support, and say briefly which and why.
   1. Are more or fewer people coming than before? (attendance over the past quarter; needs Service Attendance)
   2. Are we welcoming newcomers well and helping them belong? (needs People - Added or People)
   3. How healthy is our church overall? (the past year: new people, groups, serving, members; needs People)
   4. How do we compare with similar churches? (needs Service Attendance or Members)
   5. What do these measures mean? (plain explanations, and what other church leaders say)
5. Wait for their choice. Write plainly, explain terms the first time, start with what is going well, and end each answer with two or three questions they could ask next.

## When they choose
- Attendance: use the ghc-service-attendance skill.
- Welcoming newcomers: use the ghc-visitor-report skill.
- Overall health: use the ghc-church-health skill.
- Compare with similar churches: use get_church_metrics_benchmarks, leaving church_code out unless one was given. Start with filter ["size"] and the measures this church records among Service Attendance, Service Attendance Adults, Members, Group People, Volunteers and People - Added, over the past 13 weeks. If it helps, repeat with ["state", "denomination"] and say it is a different group of churches. Never name or describe a single church. For each measure say how many churches were compared (peer_churches) and where this church sits in plain words, for example "higher than about 8 in 10 similar churches"; a high or low position is not good or bad by itself. A measure under withheld has too few similar churches to report: say so. Missing weeks are not zero; People - Added is an average per recorded week. Quote no benchmark values from memory; for research benchmarks use list_reference_sources and get_reference_source and attribute each figure to its source.
- What the measures mean: ask which measure or word they want explained, or offer attendance, new people, members, group people, volunteers, members lost and professions of faith (People Professed). Explain each in one or two plain sentences, say how this church's data records it (members are people tagged as connected), and what it can and cannot tell them. For the lifecycle or what other churches look like, use list_reference_sources and get_reference_source, give a short summary and name the source. End by offering to look at the same measure in their data.
