---
layout: default
title: Custom Dashboards
parent: Configuration
grand_parent: Certdog
---
# Custom Dashboards

Besides the built-in dashboards, an administrator can add dashboards for everyone. A dashboard is a small JSON file
listing its widgets: a number, a bar chart, a ring, a table, a trend line or a note, each counting certificates in its
own way.

- An added dashboard is saved in the certdog database, so it is kept through upgrades and included in database backups.
- It holds no code, only what to count and how to show it.
- Every widget only counts the certificates the person looking may see, and follows the All / My teams / Mine choice
  at the top of the page. A dashboard cannot show anyone more than they could see in the certificate list.

## Adding a dashboard

1. Go to **Dashboards** and click **Manage dashboards**.
2. Under **Add a dashboard**, choose the `.json` file. certdog checks it and lists any problems, saying which widget
   is wrong and why.
3. Click **Add dashboard**. Everyone can now choose it from the **Dashboard** list, under *Added dashboards*.

Uploading a dashboard with the same `id` as one already added replaces it. **Download** saves an added dashboard
as a file, to change it or to copy it to another certdog server. **Download an example** gives a dashboard that uses
every kind of widget, as a starting point.

### Who can add dashboards

Adding, replacing and removing dashboards needs the permissions `PUT /admin/dashboards/definitions/{id}` and
`DELETE /admin/dashboards/definitions/{id}`. The Global Administrator and Infrastructure Administrator roles have them.
Anyone who can see the dashboards (`GET /dashboard/aggregate`) can view an added dashboard.

## The default dashboard

Each person can make any dashboard their own default with **Set as default**. For those who have not, an administrator
can choose the dashboard that opens for everyone, under **Default for everyone** in **Manage dashboards**. This needs
the `PUT /admin/dashboards/shared` permission. With neither, the certificate overview opens.

## Writing a dashboard

```json
{
  "schema": 1,
  "id": "expiry-by-team",
  "name": "Expiry by team",
  "description": "What expires soon, and which teams it belongs to",
  "widgets": [
    { "type": "kpi", "title": "Active certificates" },
    { "type": "kpi", "title": "Expiring in 30 days", "query": { "params": { "expiresTo": "+30d" } }, "colour": "warning" },
    { "type": "bar", "title": "Expiring in 90 days, by team", "query": { "groupBy": ["team"], "params": { "expiresTo": "+90d" } } },
    { "type": "donut", "title": "Issuers", "query": { "groupBy": ["issuer"] }, "limit": 6 },
    { "type": "trend", "title": "Active certificates by key algorithm", "query": { "months": 24, "groupBy": ["keyAlgorithm"] } }
  ]
}
```

| Field | | |
|---|---|---|
| `schema` | Required | Always `1` |
| `name` | Required | Shown in the list of dashboards. Up to 100 characters |
| `id` | Optional | 1 to 64 letters, numbers, dots, dashes or underscores. Made from the name if left out |
| `description` | Optional | Shown beside the list. Up to 500 characters |
| `widgets` | Required | 1 to 40 widgets, shown in this order |

### Widgets

| `type` | Shows | `query.groupBy` |
|---|---|---|
| `kpi` | A single number: the certificates counted, or with `where`, those with certain values | 0 to 2 dimensions |
| `bar` | A bar for each value of the first dimension. A second dimension splits each bar | 1 or 2 |
| `donut` | A ring split by one dimension, with a list of the values | 1 |
| `table` | A row for each value (or pair of values), with its count and share | 1 or 2 |
| `trend` | Active certificates at the start of each month, one line in total or one per value | 0 or 1 |
| `text` | A note or heading, from `text` (up to 2,000 characters) | None |

Every widget can have:

| Field | |
|---|---|
| `title` | The widget's heading. Required except for `kpi` and `text` |
| `sub` | A line under the heading |
| `size` | `small` (a third of the width), `half` or `full`. Numbers (`kpi`) sit side by side in a row of their own; trends are `full` and the rest `half` unless set |
| `query` | What to count: `groupBy` and `params` (below), and for a trend, `months` (2 to 60, 12 if left out) |
| `limit` | How many values to show (1 to 50). The rest are put together as *Other*; dates are cut instead |
| `labels` | Names for values, e.g. `{ "true": "TLS", "false": "Other" }` |
| `link` | `false` stops values linking to the certificate list |

A `kpi` can also have:

| Field | |
|---|---|
| `where` | Count only rows with these values, e.g. `{ "hasOwner": "false" }`, or a list: `{ "team": ["team-id-1", "team-id-2"] }`. Each dimension used must be in `query.groupBy` |
| `show` | `count` (the default), or `percent` for the share of all the certificates counted |
| `colour` | `accent`, `good`, `warning`, `critical`, `pqc`, `rsa` or `ecc` |

A `table` can also have `headings`, naming its columns, e.g. `{ "team": "Owning team" }`.

### Dimensions

| Dimension | |
|---|---|
| `keyAlgorithm` | Key algorithm: RSA, ECC, ML-DSA… |
| `keySize` | Key size, curve or ML-DSA level |
| `hash` | Signature hash |
| `quantumSafe` | Whether the key is post-quantum: `true` or `false` |
| `issuer` | The issuing CA |
| `team` | The team |
| `expiryYear`, `expiryMonth`, `expiryDay` | When it expires. Keep `expiryDay` to a short window with `expiresFrom` and `expiresTo` |
| `issuedYear`, `issuedMonth` | When it was issued |
| `tls` | Whether it is a TLS server certificate |
| `lifetime` | Its lifetime: `47`, `100`, `200`, `398` days or `longer` |
| `wildcard`, `selfSigned`, `hasOwner` | `true` or `false` |
| `renewal` | How it is renewed: `acme`, `est`, `scep`, `autoRenew`, `synced`, `imported` or `certdog` |
| `commonName` | Its common name |
| `outcome` | What happened to it: renewed, expired, revoked… (not for trends) |
| `renewedToIssuer` | The CA its renewal came from (not for trends) |

Values of `issuer`, `team` and `keyAlgorithm`, and of `commonName`, link to the matching active certificates in the
certificate list.

### Query parameters

By default only active certificates are counted. `query.params` can change what is counted:

| Parameter | |
|---|---|
| `status` | `active` (the default), `all`, `expired` or `revoked` |
| `activeAt` | Count the certificates active on this date |
| `issuedFrom`, `issuedTo` | Issued on or after, or before, a date |
| `expiresFrom`, `expiresTo` | Expiring on or after, or before, a date |
| `issuer` | Only these issuers: a list of issuer DNs |
| `ca` | `true` for CA certificates only, `false` to leave them out |
| `quantumSafe` | `true` or `false` |

Dates are written `2027-01-31`, or relative to the day the dashboard is viewed: `today`, `+30d`, `-2w`, `-6m`, `+1y`.
A trend can only use `issuer`, `ca` and `quantumSafe`.

The scope (All / My teams / Mine) is never a parameter: it is always the one chosen on the page.

### Performance

Widgets asking exactly the same question share one request. With very many certificates, grouping by `commonName` or
`expiryDay` over a long period returns many rows: keep those to a short window, or use a `limit`.
