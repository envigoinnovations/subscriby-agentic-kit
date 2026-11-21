# REST endpoints: REST API, the `pass-roster` entity

Generated from the Subscriby catalogue (version 2026-05-01) by `npm run sync`; `npm run check` fails on a hand edit. Base URL `https://api.subscriby.net`; every request carries `Authorization: Bearer <token>`; every POST, PATCH, PUT and DELETE carries an `Idempotency-Key`. The MCP twins column names the tool that runs the same action over MCP.

## `pass-roster`

| Method | Path | Ability | Summary | MCP twins |
| --- | --- | --- | --- | --- |
| GET | `/v1/projects/{project}/pass-roster` | `project-user:view-any` | List the roster | `get_pass_roster` |

### GET `/v1/projects/{project}/pass-roster`

```bash
curl "https://api.subscriby.net/v1/projects/$PROJECT_ID/pass-roster?plan_id=$PLAN_ID&from=2026-11-01T00:00:00Z" \
  -H "Authorization: Bearer <token>"
```

A page of the members holding at least one date of the span, **by name**, 25 per page (`per_page` 1 to 100). The span is eight weeks behind now through eight weeks ahead unless `from` or `to` says otherwise: a date is a column when it ends after `from` and starts before `to`. `plan_id` keeps to one plan's dates and holders, as **Filter by Plan** does; `search` keeps the members whose name or email contains the text, as the page's search box does.

The gate is `project-user:view-any`, the members list's own, because the rows are members. `email` and `billing_email` appear only for a token that also holds `project-user:view`, exactly as on the members endpoint.

| Field        | Type   | Notes                                                                                                                                                                                                                 |
| ------------ | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `member`     | object | The member as the members endpoint shows them.                                                                                                                                                                        |
| `dates`      | array  | One entry per date held among the columns, in the columns' order: `window_id`, `standing`, `claim_id`, `subscription_id`, `plan_name`, `from_series`, `moved_from_window_id` and `last_reminded_at`.                 |
| `departures` | array  | One entry per cancelled column the member was moved off: `window_id` (the date left), `to_window_id` (null when the pass was ended instead), `reason`, `moved_at` and `move_id`, the hop `pass.holder_moved` carries. |

`standing` is one of the roster's words:

| Standing  | Meaning                                                                                              |
| --------- | ---------------------------------------------------------------------------------------------------- |
| `in`      | Admitted to the date.                                                                                |
| `queued`  | In the join queue, admitted when the date opens.                                                     |
| `holds`   | Holds the date and has not joined the queue yet: the one to nudge.                                   |
| `missed`  | Held the date and never joined; the date ran without them.                                           |
| `ended`   | The date ended, or access to it was taken away.                                                      |
| `covered` | Holds the date through another purchase as well, and that purchase is the one that admits them.      |

A member who holds one date through two purchases carries the entry that says most about the day, so a season's covered claim never hides the admitted one.

Under `meta`, beside the paging, ride `span` (`from` and `to`, ISO 8601), `dates` (the columns, each with `id`, `plan_id`, `plan_name`, `starts_at`, `ends_at`, `timezone`, `local_range` and `status`), `moved_to_dates` (the dates beyond the span that holders were moved onto, in the same shape) and `relocations` (every move off a column folded by destination: `from_window_id`, `to_window_id`, `count` and `last_moved_at`). For whether a date is on sale and how many hold it, read it on the pass windows endpoint by its id.

**Parameters**

- `project` (path, string, required): The project, resolved by the route binder.
- `plan_id` (query, string or null): One pass or series plan of the project only; the dates and the members narrow together, as **Filter by Plan** does.
- `search` (query, string or null): Keep the members whose name or email contains this text, up to 100 characters, as the page's search box does.
- `from` (query, string or null): The earliest instant a date may end to be among the columns, ISO 8601; eight weeks before now when omitted.
- `to` (query, string or null): The latest instant a date may start to be among the columns, ISO 8601; eight weeks after now when omitted.
- `page` (query, integer): The 1-based page to return. A page past the last answers an empty `data` array with `meta.total` still filled, so a loop can stop without guessing.
- `per_page` (query, integer): Rows per page, 1 to 100. A higher value clamps to the cap silently. Defaults to 25.
- `sort_by` (query, string): The column to order by. Defaults to `created_at`; a column the endpoint does not offer falls back to the default rather than failing.
- `sort_direction` (query, string): `asc` or `desc`. Defaults to `desc`.
- `limit` (query, integer): Legacy alias of `per_page`, kept for clients that predate it. `per_page` wins when both are sent.

