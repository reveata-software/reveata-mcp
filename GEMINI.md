# Reveata

The `reveata` MCP server reads the user's Reveata web analytics. The first time, run
`/mcp auth reveata` to sign in. The user picks the websites and permissions to share.

- Start with `list_websites` when the website isn't named, then pass its domain as `website`.
- Totals and trend for a range: `get_overview`. Over time: `get_timeseries`. Top pages,
  sources, channels, countries, devices: `get_breakdown` (`dimension`, `metrics`). Revenue per
  channel: `get_revenue_by_channel`. Online now: `get_realtime`. Goals: `get_goals_report`.
  Funnels: `list_funnels`, then `get_funnel_report`.
- Periods: today, yesterday, last_24h, last_7d, last_30d, last_12m, week_to_date,
  month_to_date, year_to_date, all, or custom with `from` and `to` (YYYY-MM-DD), in the website's
  timezone.
- Money is in integer minor units (cents) of the website currency. Rates are percentages from 0
  to 100. Durations are in seconds.
- Tools that change data (create, update, delete, reset, track and test tools) only run with
  `confirm: true`. Use them only when asked: say exactly what will change, wait for the user's
  go-ahead, then call with `confirm: true`. Pass the same `idempotencyKey` when retrying.
- Never invent numbers. `revenue_hidden` means the site admin hides revenue for this user's
  role. `insufficient_scope` and `website_not_in_scope` mean the user should run
  `/mcp auth reveata` again and approve that permission or website.
