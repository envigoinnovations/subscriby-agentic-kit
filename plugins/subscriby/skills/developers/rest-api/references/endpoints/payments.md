# REST endpoints: REST API, the `payments` entity

Generated from the Subscriby catalogue (version 2026-05-01) by `npm run sync`; `npm run check` fails on a hand edit. Base URL `https://api.subscriby.net`; every request carries `Authorization: Bearer <token>`; every POST, PATCH, PUT and DELETE carries an `Idempotency-Key`. The MCP twins column names the tool that runs the same action over MCP.

## `payments`

| Method | Path | Ability | Summary | MCP twins |
| --- | --- | --- | --- | --- |
| GET | `/v1/payments` | `payment:view-any` | List payments | `list_payments` |
| GET | `/v1/payments/{payment}` | `payment:view` | Get a payment | `get_payment` |

### GET `/v1/payments`

```bash
curl "https://api.subscriby.net/v1/payments?status=failed&from=2026-11-01" \
  -H "Authorization: Bearer <token>"
```

The payments across every project the token reaches, newest first, paged with `page` and `per_page` (default 25; `limit` is accepted as an alias). `project_id` keeps to one project, `status` to one of `successful`, `failed`, `pending` or `refunded`, `plan_id` and `method_id` to one plan or gateway, `connector` to the projects whose live installation is that connector, `from` and `to` to a span of moments (a date alone for `to` runs to the end of that day), and `search` matches the gateway references, the subscription's payment id, or a member, plan or project name, as the page's search box does.

A token minted with `scope:project:<uuid>` entries lists only the payments of those projects, and a payment of any other project is `404 RESOURCE_NOT_FOUND` on the detail endpoint. Amounts are as paid, in the currency of each row, never converted; the raw payload the gateway sent is kept for audit and never travels.

**Parameters**

- `project_id` (query, string or null): Keep to one project's payments.
- `status` (query, string): Match one status: `successful`, `failed`, `pending` or `refunded`. An unknown value is refused.
- `plan_id` (query, string or null): Keep to payments for one plan.
- `method_id` (query, string or null): Keep to payments through one payment method.
- `connector` (query, string or null): Keep to projects whose live installation is this connector, by key.
- `from` (query, string or null): Keep to payments that occurred at or after this moment, ISO 8601 or a date.
- `to` (query, string or null): Keep to payments that occurred at or before this moment, ISO 8601 or a date; the end of that day when a date alone is given.
- `search` (query, string or null): Match the gateway references, the subscription's payment id, or the member's, plan's or project's name, as the page's search box does.
- `page` (query, integer): The 1-based page to return. A page past the last answers an empty `data` array with `meta.total` still filled, so a loop can stop without guessing.
- `per_page` (query, integer): Rows per page, 1 to 100. A higher value clamps to the cap silently. Defaults to 25.
- `sort_by` (query, string): The column to order by. Defaults to `created_at`; a column the endpoint does not offer falls back to the default rather than failing.
- `sort_direction` (query, string): `asc` or `desc`. Defaults to `desc`.
- `limit` (query, integer): Legacy alias of `per_page`, kept for clients that predate it. `per_page` wins when both are sent.


### GET `/v1/payments/{payment}`

One payment with everything the transaction flyout shows: the member and the plan by name, the gateway with its `mode` and the two references it gave, the fee Subscriby calculated on it, why it was billed and, for a failed charge, the gateway's words in `failure_reason`.

`billing_reason` is `subscription_create` for the first charge of a purchase, `subscription_cycle` for a renewal, `access_code` for a redeemed code, `refund` for a refund row, `backfill` for a row written by a data repair, or null when the gateway gave none. `status_label` and `provider_label` are in the token holder's language.

**Parameters**

- `payment` (path, string, required): The payment, resolved by the route binder.

