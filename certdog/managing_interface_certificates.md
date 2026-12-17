---
layout: default
title: Managing Certificates Issued Through EST, SCEP and ACME
parent: Protocols
grand_parent: Certdog
keywords: ["department", "delegate", "revoke device certificates", "Users Can See", "Can Revoke Others", "service team", "find EST certificates", "find SCEP certificates", "find ACME certificates"]
---

# Managing Certificates Issued Through EST, SCEP and ACME

> This applies from certdog 2.0

An [EST](est.html), [SCEP](scep.html) or [ACME](acme.html) service is often set up for one department. For example, the infrastructure department asks for an EST service for its routers. An administrator creates the service, and the department is given the service's URL and the secrets (or EAB keys) for its devices

Later, the department will want to find the certificates its devices obtained, and revoke some of them (e.g. a device is lost or replaced). This page describes how to let the people in that department do this themselves, from the console or by automation (REST API or PowerShell), **without changing the global settings** for everyone else

## How the Certificates Are Owned

Each service calls certdog with its own account. When the service is created with **Create Team and User** (**Auto Generate Credentials** for ACME), a team and a user are created for it, for example *ESTTeam-Routers* and *ESTUser-Routers*. Every certificate issued through the service:

* Belongs to the service's **team**
* Is owned by the service's **user** (the service account)

So, by default, only administrators can see and revoke them. The people in the department are not members of the service's team and do not own the certificates

The service's team and user are shown when editing the service: under **Advanced** for EST, and as the **Team ID** and **User ID** for SCEP and ACME, each with a **View** button

## What Users Need

For a user who is not an administrator to find and revoke these certificates:

1. **They must be able to see them**. This needs *Users Can See* set to *Teams Certificates* (or *All Certificates*), and the user must be a **member of the service's team**. *Teams Certificates* means the certificates of every team the user is a member of
2. **They must be allowed to revoke them**. The user does not own the certificates (the service account does), so this needs *Can Revoke Others*. Unless the user can see all certificates, they must also **share a team with the owner**, i.e. the service account. Being a member of the service's team covers this too
3. **Their role must allow searching and revoking**, e.g. ``POST /certs/search/page`` and ``POST /certs/revoke``

*Users Can See* and *Can Revoke Others* are global settings (see [Settings](settings.html)), but from certdog 2.0 they can also be set **on a role** (see [Additional Permissions](roles.html#additional-permissions)). A role that sets them overrides the global setting for the members of teams that have that role. So these permissions can be given to one department only

## Recommended Setup

This keeps the service account's permissions unchanged, and gives the extra permissions only to the department's users. The example is for the infrastructure department and its EST service *Routers*. It is the same for SCEP and ACME services

### 1. Create a Role for the Department

Select **Roles** from the menu and click **Add New Role** (see [Add a Role](roles.html#add-a-role)):

* **Role Name**. e.g. *Infrastructure Certificate Managers*
* **Common Roles**. Choose *Certificate Manager* to start from. It allows searching, viewing and revoking certificates, but also importing, deleting, moving certificates to another team and changing their owner. Click **Customise Endpoints...** and remove any of these you do not want the department to have (e.g. ``POST /certs/import``, ``DELETE /certs/{id}``, ``POST /certs/moveteam`` and ``POST /certs/changeowner``). Keep ``POST /certs/search/page``, ``GET /certs/{id}``, ``GET /certs/revocationreasons`` and ``POST /certs/revoke``
* Under **Additional Permissions**:
  * **Users Can See**. *Teams Certificates*
  * **Can Revoke Others**. On

Do not add end points for requesting certificates to this role (see [Things to Be Aware Of](#things-to-be-aware-of))

Click **Add Role**

### 2. Create a Team for the Department's Users

Create a team, e.g. *Infrastructure*, and give it the *Infrastructure Certificate Managers* role (see [Add a Team](teams.html#add-a-team)). Add the department's users to it. Do **not** add the service account

The team does not need any *Permitted Certificate Issuers* for this

### 3. Add the Users to the Service's Team

Edit the service's team (e.g. *ESTTeam-Routers*, click **View** next to the team on the service's page) and add the same users to it (see [Add a User to a Team](teams.html#add-a-user-to-a-team)). Leave the team's roles as they are (*EST Service*, *SCEP Service* or *ACME Service*)

The users can now see the service's certificates (they are members of its team) and revoke them (their role allows it, and they share the team with the service account). The service account is not a member of the *Infrastructure* team, so it does not get the new role

If the department has several services (e.g. an EST and a SCEP service), add the users to each service's team. The one *Infrastructure* team and role are enough

## Finding and Revoking the Certificates

### In the Console

From the menu choose **Certificates**. To list the service's certificates, use the filters on the left (see [Searching Certificates](searching_certificates.html#filters)):

* **Team**. Choose the service's team, e.g. *ESTTeam-Routers*
* Or **Owner**. Choose the service account, e.g. *ESTUser-Routers*

Add the search box (e.g. a device's name, as it appears in the subject) or other filters to narrow it down. To find certificates by how they were issued, add the **Issued via** condition (*EST*, *SCEP* or *ACME*). For ACME, the **Extra info** of each certificate holds the ACME account it was issued to (*Issued from ACMEAccount : &lt;KID&gt;*)

Save the search so it is one click away next time (see [Saving Searches](searching_certificates.html#saving-searches))

Click a certificate and revoke it as described in [Revoking a Certificate](revoking_a_certificate.html)

### By Automation

The REST API and the [PowerShell module](powershell_module.html) use the same permissions as the console, so the setup above also applies to them

With the PowerShell module, log in as the user (or with an API token for the user), then search and revoke. For example:

```powershell
Connect-Certdog -url https://certdog.example.com/certdog/api -credential jsmith

# The certificates of the service's team
$certs = Search-Certs -teamId <ID of ESTTeam-Routers> -status active -all

# Or those owned by the service account
$certs = Search-Certs -ownerUsername ESTUser-Routers -status active -all

# Revoke the certificate for one device
Search-Certs -teamId <ID of ESTTeam-Routers> -subjectDn "router-0042" | Revoke-Cert -reason superseded -Confirm
```

With the REST API, call ``POST /certs/search/page`` (with ``teamId`` or ``ownerUsername``) and then ``POST /certs/revoke``. See [REST API Overview](rest_api_overview.html)

Note that only administrators (or users whose role permits it, e.g. *User Manager*) can create API tokens. An administrator creates the token for the user (see [API Tokens](users.html#api-tokens)). A token has the same permissions as its user

## Things to Be Aware Of

* **Teams Certificates covers all of a user's teams**. If the department's users are members of other teams, they will also see (and be able to revoke) those teams' certificates. The most permissive value of all their roles is used. See [Combining Roles](roles.html#combining-roles)
* **Members of the service's team also get the service role**. The users get the few end points of the *EST Service*, *SCEP Service* or *ACME Service* role (e.g. requesting a certificate from a CSR), and the service team's *Permitted Certificate Issuers*. So they could request certificates from the service's issuer through the API. If this is not acceptable, do not use this setup: have an administrator revoke the certificates instead (see [Other Options](#other-options))
* **Do not share the service account**. Giving the department the service account's password or an API token for it would also work, but devices and people would then share one identity, and the logs would not show who revoked a certificate
* **Approval workflows still apply**. If a [workflow](workflows.html) obtains approval on the *Certificate Revocation Requested* trigger, the department's revocations wait for approval as usual

## Other Options

* **Only the department uses certdog** (or it is acceptable for everyone). Set *Users Can See* to *Teams Certificates* and *Can Revoke Others* on in the global [Settings](settings.html), and add the users to the service's team. This changes the behaviour for every user whose roles use the global setting
* **ACME clients can revoke their own certificates**. An ACME client can revoke a certificate it obtained with its account key (e.g. ``certbot revoke --cert-path ...``), without logging in to certdog. Certificates requested through an account created with an EAB key also record the user the key was created for (see [ACME](acme.html#certificates-requested-on-behalf-of-the-eab-user)). This is for the audit trail only: it does not let that user see or revoke the certificate in certdog
* **EST and SCEP have no revocation operation**. Certificates must be revoked in certdog. Disabling or deleting a device's secret (EST) or a challenge secret (SCEP) stops it being used again, but does not revoke a certificate already issued
* **An administrator revokes on request**. No setup is needed, but every revocation goes through an administrator. An administrator can also move certificates to the department's own team (**Move to another team** in the certificate's menu), after which the department can manage them with its existing roles
