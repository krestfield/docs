---
layout: default
title: Screen Shots
parent: Getting Started
nav_order: 50
grand_parent: Certdog
---

# Certdog Screen Shots

### Sign In

Sign in with a local or Active Directory account, or with single sign-on (OAuth) when configured

<img src="./images/login_page_sso.png" alt="The certdog sign-in screen" style="zoom:67%;" />

### Dashboards

A choice of dashboards, each looking at the certificate estate in a different way. Make any of them your default, and
add your own (see [Dashboards](dashboards.html))

**Certificate overview**: expiry, issuers, key algorithms, recent activity and revocation monitoring

![Certificate overview dashboard](./images/dashboard_overview.png)

**PQC readiness**: which algorithms are in use, and how far the move to post-quantum has got

![PQC readiness dashboard](./images/dashboard_pqc_readiness.png)

**Expiry galaxy**: every CA and its certificates, orbiting at their days to expiry

![Expiry galaxy dashboard](./images/dashboard_expiry_galaxy.png)

**Trust map**: roots, issuing CAs and the certificates under them: what a CA problem would hit

![Trust map dashboard](./images/dashboard_trust_map.png)

**Renewal readiness**: how many renewals shorter public certificate lives will bring, and how many are automated

![Renewal readiness dashboard](./images/dashboard_renewal_readiness.png)

**CA migration**: certificates moving from one CA to another over time

![CA migration dashboard](./images/dashboard_ca_migration.png)

**Custom dashboards**: administrators can add dashboards for everyone (see [Custom Dashboards](custom_dashboards.html))

![A custom dashboard](./images/dashboard_custom_example.png)

### Certificates

Search, filter and save views of the certificate estate, choose the columns to show, and page quickly through very
large numbers of certificates (see [Viewing Certificates](viewing_certificates.html))

<img src="./images/viewing_certs_list.png" alt="The certificates view" style="zoom:67%;" />

Select a certificate to see its details, chain and history in a side pane without leaving the list

<img src="./images/viewing_certs_pane.png" alt="The certificate details pane" style="zoom:67%;" />

### Certificate Search

Filters, saved searches, and conditions on any certificate field, such as extended key usage and key size

<img src="./images/searching_certs_conditions.png" alt="Searching with conditions" style="zoom:67%;" />

### Certificate Details

Everything about a certificate on one page: identity, key and signature, ownership and monitoring, extensions, chain,
history, and notes and alerts. Renew or download it from the same page

<img src="./images/viewing_certs_details.png" alt="The certificate details page" style="zoom:67%;" />

### Request a Certificate with a DN

Request a certificate by providing a Distinguished Name

<img src="./images/request_from_dn.png" alt="Requesting a certificate from a DN" style="zoom:50%;" />

### Request a Certificate from a CSR

Request a certificate from a Certificate Signing Request

<img src="./images/request_from_csr.png" alt="Requesting a certificate from a CSR" style="zoom:50%;" />

### Download Options

If the system generates the keys (as when requesting using a DN), the certificate and keys are available in several formats, including JKS and PKCS#12

<img src=".\images\download_options_ss.png" alt="image-20210222091304432" style="zoom:67%;" />

### Notifications

Send notifications to everyone, teams or users, shown under the bell and optionally emailed

<img src="./images/notifications_send.png" alt="Sending a notification" style="zoom:67%;" />

### Logs

Live log monitoring

<img src="./images/logs1.png" alt="View Logs" style="zoom:67%;" />

### Teams

Permissions on specific Certificate Issuers are managed via Teams

<img src=".\images\teams_ss.png" alt="image-20210222091845017" style="zoom:67%;" />

<img src=".\images\teams2_ss.png" alt="image-20210222091923483" style="zoom:67%;" />

### Certificate Issuers

Support for multiple issuers from the same system, including Microsoft ADCS, Keyfactor EJBCA, HashiCorp Vault and other certdog servers

<img src="./images/issuers_list.png" alt="Certificate Issuers" style="zoom:50%;" />

### Email Settings

Emails can be sent on issue and also as reminders of upcoming expiry

<img src=".\images\email_settings_ss.png" alt="image-20210222151615899" style="zoom:67%;" />

Contact [Krestfield Support](mailto:support@krestfield.com) for more details
