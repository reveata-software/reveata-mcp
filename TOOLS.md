# Reveata MCP tools

The server lists only the tools your connection is allowed to use. Read tools never change anything. Write tools ask you to confirm first, and destructive ones are marked as such.


**78 tools (45 read, 33 write, 10 of them destructive) in 9 groups.** 52 of them can be granted at the OAuth sign-in; the other 26 need an account access token with the permission.

### Analytics

| Tool                     | What it does                                                          | Kind | Permission       | Sign-in |
| ------------------------ | --------------------------------------------------------------------- | ---- | ---------------- | ------- |
| `get_overview`           | Totals for a date range: visitors, revenue, conversion rate and more. | read | `analytics:read` | OAuth   |
| `get_timeseries`         | Metrics per hour, day, week or month for charts.                      | read | `analytics:read` | OAuth   |
| `get_breakdown`          | Top values of any dimension with the metrics you choose.              | read | `analytics:read` | OAuth   |
| `get_revenue_by_channel` | Revenue, payments and conversion rate per channel.                    | read | `analytics:read` | OAuth   |
| `get_new_vs_returning`   | Every metric for first-time versus returning visitors.                | read | `analytics:read` | OAuth   |
| `get_not_found_pages`    | Pages that answered 404, and the pages linking to them.               | read | `analytics:read` | OAuth   |
| `get_pages`              | Top pages.                                                            | read | `analytics:read` | OAuth   |
| `get_entry_pages`        | Pages visits started on.                                              | read | `analytics:read` | OAuth   |
| `get_exit_pages`         | Pages visits ended on.                                                | read | `analytics:read` | OAuth   |
| `get_referrers`          | Top referring websites.                                               | read | `analytics:read` | OAuth   |
| `get_channels`           | Acquisition channels, including AI assistants.                        | read | `analytics:read` | OAuth   |
| `get_campaigns`          | Top UTM campaigns.                                                    | read | `analytics:read` | OAuth   |
| `get_countries`          | Top countries.                                                        | read | `analytics:read` | OAuth   |
| `get_regions`            | Top regions and states.                                               | read | `analytics:read` | OAuth   |
| `get_cities`             | Top cities.                                                           | read | `analytics:read` | OAuth   |
| `get_devices`            | Desktop, mobile and tablet.                                           | read | `analytics:read` | OAuth   |
| `get_browsers`           | Top browsers.                                                         | read | `analytics:read` | OAuth   |
| `get_operating_systems`  | Top operating systems.                                                | read | `analytics:read` | OAuth   |
| `get_hostnames`          | Domains and subdomains pages were viewed on.                          | read | `analytics:read` | OAuth   |
| `get_outbound_links`     | Links to other websites people clicked.                               | read | `analytics:read` | OAuth   |

### Websites and settings

| Tool                          | What it does                                                                       | Kind              | Permission       | Sign-in      |
| ----------------------------- | ---------------------------------------------------------------------------------- | ----------------- | ---------------- | ------------ |
| `list_websites`               | Websites this connection can reach, with your role on each.                        | read              | `websites:read`  | OAuth        |
| `get_website`                 | One website with its timezone and reporting currency.                              | read              | `analytics:read` | OAuth        |
| `get_realtime`                | Who is on the website right now, with top pages, countries and sources.            | read              | `analytics:read` | OAuth        |
| `create_website`              | Add a website and get its tracking id.                                             | write             | `websites:write` | access token |
| `get_website_settings`        | Exclusions, cookieless mode, public dashboard, attribution and other settings.     | read              | `settings:read`  | access token |
| `update_website`              | Change exclusions, domains, cookieless mode, public dashboard, currency, timezone. | write, idempotent | `settings:write` | access token |
| `update_attribution_settings` | Change the attribution model and window, renewals and refunds.                     | write, idempotent | `settings:write` | access token |

### Visitors

| Tool                  | What it does                                                       | Kind              | Permission       | Sign-in      |
| --------------------- | ------------------------------------------------------------------ | ----------------- | ---------------- | ------------ |
| `search_visitors`     | Find visitors by identity, page, goal, location, device or source. | read              | `analytics:read` | OAuth        |
| `get_visitor_journey` | One visitor’s profile, sessions, goals, payments and events.       | read              | `analytics:read` | OAuth        |
| `identify_visitor`    | Attach your user id and email to a visitor from your backend.      | write, idempotent | `identify:write` | access token |

### Goals and funnels

| Tool                    | What it does                                                 | Kind                           | Permission      | Sign-in |
| ----------------------- | ------------------------------------------------------------ | ------------------------------ | --------------- | ------- |
| `get_goals_report`      | Completions, conversion rate and revenue for every goal.     | read                           | `goals:read`    | OAuth   |
| `get_goal_properties`   | One goal with its sources, pages and custom property values. | read                           | `goals:read`    | OAuth   |
| `list_goal_completions` | Individual goal completions of the last 30 days.             | read                           | `goals:read`    | OAuth   |
| `update_goal`           | Rename, recolour or hide a goal, or make it the #1 KPI.      | write, idempotent              | `goals:write`   | OAuth   |
| `reset_goal`            | Remove a goal’s display settings (completions are kept).     | write, destructive, idempotent | `goals:write`   | OAuth   |
| `track_goal`            | Record a goal from a trusted source, credited to a visitor.  | write                          | `goals:write`   | OAuth   |
| `list_funnels`          | Saved funnels and their steps.                               | read                           | `funnels:read`  | OAuth   |
| `get_funnel_report`     | Drop-off, conversion and timing per funnel step.             | read                           | `funnels:read`  | OAuth   |
| `create_funnel`         | Save a funnel of page and goal steps.                        | write                          | `funnels:write` | OAuth   |
| `update_funnel`         | Rename a funnel or replace its steps.                        | write, idempotent              | `funnels:write` | OAuth   |
| `delete_funnel`         | Delete a saved funnel.                                       | write, destructive, idempotent | `funnels:write` | OAuth   |

### Revenue and integrations

| Tool                       | What it does                                               | Kind              | Permission       | Sign-in      |
| -------------------------- | ---------------------------------------------------------- | ----------------- | ---------------- | ------------ |
| `list_payments`            | Recent payments with the source each one is attributed to. | read              | `payments:read`  | access token |
| `get_customers_summary`    | Customers, new customers and lifetime value.               | read              | `payments:read`  | access token |
| `get_subscription_metrics` | MRR, ARR, churn and trial conversion.                      | read              | `payments:read`  | access token |
| `list_integrations`        | Payment providers with their sync and webhook health.      | read              | `settings:read`  | access token |
| `test_integration`         | Check a payment provider connection.                       | write, idempotent | `settings:write` | access token |

### Segments and notes

| Tool             | What it does                            | Kind                           | Permission       | Sign-in |
| ---------------- | --------------------------------------- | ------------------------------ | ---------------- | ------- |
| `list_segments`  | Your saved segments.                    | read                           | `segments:read`  | OAuth   |
| `create_segment` | Save a set of filters as a segment.     | write                          | `segments:write` | OAuth   |
| `update_segment` | Rename a segment or change its filters. | write, idempotent              | `segments:write` | OAuth   |
| `delete_segment` | Delete a segment.                       | write, destructive, idempotent | `segments:write` | OAuth   |
| `list_notes`     | Notes pinned to days on the charts.     | read                           | `notes:read`     | OAuth   |
| `create_note`    | Pin a note to a day on the charts.      | write                          | `notes:write`    | OAuth   |
| `update_note`    | Edit a chart note.                      | write, idempotent              | `notes:write`    | OAuth   |
| `delete_note`    | Delete a chart note.                    | write, destructive, idempotent | `notes:write`    | OAuth   |

### Alerts

| Tool                | What it does                                         | Kind                           | Permission     | Sign-in |
| ------------------- | ---------------------------------------------------- | ------------------------------ | -------------- | ------- |
| `list_alerts`       | Traffic and revenue alerts and scheduled reports.    | read                           | `alerts:read`  | OAuth   |
| `get_alert_history` | When alerts fired and how each delivery went.        | read                           | `alerts:read`  | OAuth   |
| `create_alert`      | Create an alert or a weekly or monthly report.       | write                          | `alerts:write` | OAuth   |
| `update_alert`      | Pause an alert or change its condition and channels. | write, idempotent              | `alerts:write` | OAuth   |
| `delete_alert`      | Delete an alert.                                     | write, destructive, idempotent | `alerts:write` | OAuth   |
| `test_alert`        | Send a test through an alert’s channels.             | write                          | `alerts:write` | OAuth   |

### Bots

| Tool               | What it does                                           | Kind              | Permission       | Sign-in      |
| ------------------ | ------------------------------------------------------ | ----------------- | ---------------- | ------------ |
| `get_bot_traffic`  | Search, AI assistant and AI training crawler requests. | read              | `analytics:read` | OAuth        |
| `get_bot_rules`    | Allow and block rules per crawler, as robots.txt.      | read              | `analytics:read` | OAuth        |
| `update_bot_rules` | Allow or block crawlers.                               | write, idempotent | `settings:write` | access token |

### Team and access

| Tool                  | What it does                                             | Kind                           | Permission       | Sign-in      |
| --------------------- | -------------------------------------------------------- | ------------------------------ | ---------------- | ------------ |
| `list_team`           | Members, their roles and pending invites.                | read                           | `team:read`      | access token |
| `invite_member`       | Invite someone as viewer, editor or admin.               | write, idempotent              | `team:write`     | access token |
| `update_member_role`  | Change a member’s role.                                  | write, idempotent              | `team:write`     | access token |
| `remove_member`       | Remove someone from a website.                           | write, destructive, idempotent | `team:write`     | access token |
| `revoke_invite`       | Cancel a pending invite.                                 | write, destructive, idempotent | `team:write`     | access token |
| `list_site_keys`      | Website API keys, masked.                                | read                           | `api_keys:read`  | access token |
| `create_site_key`     | Create a website API key (secret shown once).            | write                          | `api_keys:write` | access token |
| `roll_site_key`       | Replace a site key’s secret.                             | write, destructive             | `api_keys:write` | access token |
| `revoke_site_key`     | Revoke a site key.                                       | write, destructive, idempotent | `api_keys:write` | access token |
| `list_access_tokens`  | Your account access tokens, masked.                      | read                           | `tokens:read`    | access token |
| `create_access_token` | Create a token, never stronger than the one in use.      | write                          | `tokens:write`   | access token |
| `update_access_token` | Change a token’s permissions without changing its value. | write, idempotent              | `tokens:write`   | access token |
| `revoke_access_token` | Revoke an access token.                                  | write, destructive, idempotent | `tokens:write`   | access token |
| `get_account`         | Your profile, sign-in methods and preferences.           | read                           | `account:read`   | access token |
| `update_account`      | Change your name and preferences.                        | write, idempotent              | `account:write`  | access token |

