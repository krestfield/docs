---
layout: default
title: The Menu
parent: Using Certdog
grand_parent: Certdog
nav_order: 1
keywords: ["menu", "navigation", "side menu", "where is", "sidebar"]
---

# The Menu

> This page describes the menu from certdog 2.0

The menu on the left is grouped by job. It only shows the items your roles permit (see [Roles](roles.html#what-users-see)), so most users see only the first two groups

<img src="./images/menu_sidebar.png" alt="The menu" style="zoom:40%;" />

| Group | Item | What it is for |
| --- | --- | --- |
| **Monitoring** | Dashboards | [Dashboards](dashboards.html) of the certificates you can see |
| | Revocation Monitors | [Monitoring OCSP responders and CRLs](revocation_monitor.html) |
| **Certificates** | Certificates | [Viewing](viewing_certificates.html) and [searching](searching_certificates.html) certificates |
| | My Issuers | The issuers you may request from (see [My Issuers](certificate_issuers.html#my-issuers)) |
| | Request | [Requesting a certificate](issuing-a-certificate.html), from a CSR or a DN |
| | Approvals | Your requests waiting for approval, and those you can approve (see [Workflows](workflows.html#approvals)) |
| **Administration** | **Issuers & CAs** | Certificate Issuers, Agents, Local CAs, DN Restrictions, OCSP and CSR Generators |
| | **Automation** | [Workflows](workflows.html), [Tasks](tasks.html) and [Scripts](scripts.html) |
| | **Interfaces** | [ACME](acme.html), [EST](est.html) and [SCEP](scep.html) |
| | **Users & Access** | [Users](users.html), [Teams](teams.html), [Roles](roles.html) and [Credentials](credentials.html) |
| **Management** | Notifications | [Sending notifications](notifications.html) to users |
| | **Settings** | General ([Settings](settings.html)), [Email](email_settings.html) and [Active Directory](active_directory_integration.html) |
| | **Logs** | [View Logs and Search Logs](logs.html) |

Click a group (such as **Issuers & CAs**) to open it. The group holding the page you are on opens by itself. Click the arrow at the bottom of the menu to make it narrower, showing only the icons

## Where Items Have Moved

If you are used to an earlier version of certdog, these items have moved:

| Before 2.0 | From 2.0 |
| --- | --- |
| Request > CSR Request, Request > DN Request | **Request**, then **From CSR** or **From DN** at the top of the page |
| Certificate Issuers, DN Restrictions, CSR Generators, Agents | Under **Issuers & CAs** |
| Local CAs > CA Configuration, Profiles, Key Stores | **Issuers & CAs** > **Local CAs**, then the **Configuration**, **Profiles** or **Key Stores** tab |
| Local CAs > OCSP Servers | **Issuers & CAs** > **OCSP**. OCSP servers can be signed by external CAs as well as Local CAs. Old links redirect |
| Workflows, Tasks, Scripts | Under **Automation** |
| Users, Teams, Roles, Credentials | Under **Users & Access** |
| Settings > Settings | **Settings** > **General** |
| Settings > Email Settings | **Settings** > **Email** |
| Settings > Active Directory Settings | **Settings** > **Active Directory** |
