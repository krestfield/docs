---
layout: default
title: Dashboards
parent: Using Certdog
grand_parent: Certdog
---
# Dashboards

From version 2.0, **Monitoring > Dashboards** offers a choice of dashboards, each looking at your certificates in a
different way. Choose one from the **Dashboard** list at the top of the page.

![The dashboard bar](./images/dashboard_picker.png)

Every dashboard only counts the certificates you may see in the certificate list. The **All certificates**,
**My teams** and **Mine** buttons narrow it further: to the certificates of the teams you belong to, or to those you
own. **Refresh** counts the figures again.

From version 2.0, to keep the dashboards fast with very many certificates, certdog keeps each figure it counts. A figure up to 60 seconds old is shown as it is. One up to a day old is shown straight away and counted again in the background, so the next view has the new figures. Only the first view of a dashboard after certdog starts waits for a count. The "updated" time at the top of each dashboard is when its figures were counted. Click **Refresh** to count again and wait for the up-to-date figures

Administrators can change these times in `application.properties`: `dashboard.cache.seconds` (default 60) and `dashboard.cache.stale-seconds` (default 86400, a day; 0 never shows a figure older than `dashboard.cache.seconds`)

Most numbers, bars and rows are links: click one to open the certificate list showing those certificates.

## The built-in dashboards

### Certificate overview

Expiry, issuers, key algorithms and recent activity. This is the dashboard that opens unless you (or an administrator)
choose another.

![Certificate overview](./images/dashboard_overview.png)

- **Needs attention**: certificates expiring within 7 days, those that expired in the last 30 days without being
  renewed, and failing revocation monitors.
- The **counts** across the top: active, expiring within 7 and 30 days, recently expired, revoked but still within
  their validity, and weak keys or hashes, each with its trend.
- **Upcoming expiries** week by week for the next 12 weeks, and the **issuing CAs**.
- **Key algorithms**, **key sizes and curves**, **signature hashes** and **crypto health** (weak keys, weak hashes,
  long validity and post-quantum keys).
- Certificates **issued and expired** each month over the last year.
- The certificates **expiring in the next 30 days**, and **recent certificate activity**.

Users permitted to see revocation monitors (`GET /admin/revmon/summary`) also see
[revocation monitoring](revocation_monitor.html#the-dashboard) at the bottom of this dashboard:

![Revocation monitoring on the Certificate overview](./images/dashboard_overview_revmon.png)

### PQC readiness

Which key algorithms are in use, and how far the move to post-quantum (ML-DSA and SLH-DSA) has got.

![PQC readiness](./images/dashboard_pqc_readiness.png)

- What the estate is made of: key algorithm, then key size, curve or ML-DSA level.
- A readiness score, and what to **fix first**: RSA below 2048 bits, SHA-1 and MD5, CA certificates and certificates
  valid after 2030.
- **Quantum deadline exposure**: certificates by the year they expire, against the dates NIST plans to deprecate (2030)
  and disallow (2035) RSA and ECC.
- The share of post-quantum certificates over the last 12 months and where the trend leads, and for each issuer,
  whether it can issue ML-DSA and how many of its certificates already use it.

### Expiry galaxy

Every CA is a sun, and its certificates are planets orbiting at their days to expiry: the closer to the sun, the sooner
they expire. Red planets expire within 30 days, yellow within 90.

![Expiry galaxy](./images/dashboard_expiry_galaxy.png)

- Click a planet to list the certificates it holds.
- **Time warp** shows the galaxy as it will be in 30 days, 90 days, 6 months or a year if nothing is renewed, and
  **Play a year** runs through the year.
- Below are the burn schedule (certificates expiring each week), the certificates expiring next, and the figures for
  each CA.

### Trust map

Every root, the issuing CAs under it and the teams whose certificates depend on them: what a CA problem would hit.

![Trust map](./images/dashboard_trust_map.png)

- Click a root or CA to see its **blast radius**: how many certificates and teams depend on it, and how many
  certificates outlive it (are valid after the CA itself expires).
- Colour the certificates by **Team**, **Key** or **Expiry year**.
- A warning at the top names any CA expiring within 90 days that still has certificates depending on it.

### Renewal readiness

The CA/Browser Forum is shortening the life of public TLS certificates: to 200 days from March 2026, 100 days from
March 2027 and 47 days from March 2029. This dashboard shows how many renewals that will mean, and how many are
automated.

![Renewal readiness](./images/dashboard_renewal_readiness.png)

- **Which CAs are public?** chooses the CAs the shorter lives apply to. certdog suggests the well-known public CAs; your
  choice is saved with your account.
- How many certificates last longer than each limit, and the renewals each month to 2029.
- How certificates are renewed (ACME, EST, SCEP, auto-renew, synced or by hand), what makes renewal harder (no owner,
  wildcards, self-signed…), and the teams with the most manual renewals.

### CA migration

Follow the move of certificates from one CA to another, for example from a CA that is about to expire.

![CA migration](./images/dashboard_ca_migration.png)

- **+ New migration** chooses the old CA (or CAs), the new one and the date the migration started. You can save several
  migrations and switch between them with **Change**; they are saved with your account.
- How far the migration has got, what is left on the old CA, and whether the old CA expires before the last certificate
  is likely to move.
- Certificates issued each month by each CA (**Play the migration** animates it), where the old CA's certificates went,
  and the certificates still to move, soonest to expire first.

## Choosing your default dashboard

The dashboard that opens when you go to **Dashboards** is:

1. your own default, if you have chosen one; otherwise
2. the default an administrator chose for everyone; otherwise
3. the Certificate overview.

To make the dashboard you are looking at your default, click **Set as default**. The button then shows
**Your default**. Your default is saved with your account, so it follows you to other browsers.

### Setting the default for everyone

Administrators with the `PUT /admin/dashboards/shared` permission can choose the dashboard that opens for people who
have not chosen their own:

1. Click **Manage dashboards**.
2. Under **Default for everyone**, choose the dashboard and click **Save**.

Choose *None* to go back to the Certificate overview.

## Animations

Some dashboards animate as they load (the galaxy's orbits, the trust map's lines, numbers counting up). By default
they follow your system's *reduce motion* setting. **Animations on** / **Animations off** changes this for this
browser.

## Adding your own dashboards

Administrators can add dashboards for everyone from a small JSON file. These appear in the **Dashboard** list under
*Added dashboards*. See [Custom Dashboards](custom_dashboards.html).

![Manage dashboards](./images/dashboard_manage.png)

## Permissions

| Permission | Allows |
|---|---|
| `GET /dashboard/overview` | The Certificate overview |
| `GET /dashboard/aggregate` | The other built-in dashboards, and added dashboards |
| `GET /admin/revmon/summary` | Revocation monitoring on the Certificate overview |
| `PUT /admin/dashboards/definitions/{id}`, `DELETE /admin/dashboards/definitions/{id}` | Adding, replacing and removing dashboards |
| `PUT /admin/dashboards/shared` | Choosing the default dashboard for everyone |

The dashboards only ever show the certificates the user can see (see [Roles](roles.html)).

Links to the old dashboard (`#/monitoring/dashboard`) open the Certificate overview.
