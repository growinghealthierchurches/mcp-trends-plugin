# Growing Healthier Churches

<!-- Created: 2026-12-17 13:30 (Australia/Brisbane). Revised: 2026-12-17 22:55 (skill names). Revised: 2026-12-31 23:13 (monthly check skill). -->

Helps pastors and church leaders see how their church is going, using weekly records from their church management system through the Growing Healthier Churches (GHC Trends) connector.

## What it adds

The plugin connects the GHC Trends server and adds five skills:

- **ghc-start-here**: welcomes a new user and offers a short menu of plain questions.
- **ghc-service-attendance**: are more or fewer people coming, compared with the previous quarter.
- **ghc-church-health**: new people, connection into groups and serving, membership and loss over the past year.
- **ghc-visitor-report**: how well newcomers are welcomed and connected, with three suggested actions.
- **ghc-monthly-data-check**: last month's figures checked for data problems, emerging trends and situations to watch.

Each analysis starts with what is going well, then what needs attention, in plain language. Comparisons with other churches are context, not a score, and research figures are rough indicators, not pass marks.

## What it sends and where

Your questions lead Claude to call the GHC Trends server at https://ghc-mcp-server-for-trends.web.app/mcp. Claude sends a church code, a date range and metric names. The server returns weekly figures for churches your account is authorised to see; most users can see only their own church. You sign in with your Google account. The plugin is read-only, stores nothing itself and runs no scripts.

Comparisons with other churches use anonymised, aggregated figures, and are shown only when at least five similar churches exist.

## Support

Support: https://growinghealthierchurches.com/support/
Privacy policy: https://growinghealthierchurches.com/privacy-policy/
Terms: https://growinghealthierchurches.com/terms-conditions/
