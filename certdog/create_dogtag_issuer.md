---
layout: default
title: Create a Dogtag PKI Issuer
parent: Certificate Issuers
grand_parent: Certdog
keywords: ["Dogtag", "Dogtag PKI", "Red Hat Certificate System", "RHCS", "FreeIPA", "agent", "Certificate Manager Agents", "profile", "caServerCert", "connector"]
---

# Create a Dogtag PKI Issuer

> This feature is available from certdog 2.0

certdog can request certificates from, and revoke them in, a [Dogtag PKI](https://www.dogtagpki.org) Certificate Authority, through the CA's REST API. Each certdog issuer uses one of the CA's **certificate profiles**, such as ``caServerCert``

Most Dogtag profiles hold each request until a Dogtag *agent* approves it. certdog logs in as an agent, so it can approve each request itself as soon as it is made (certdog's own workflows and approvals have already run by then), or leave it for one of your Dogtag agents to approve in Dogtag. certdog can also keep a copy of the certificates the CA has issued, including those requested outside certdog (see [Certificate Sync](#certificate-sync))

Tested with Dogtag 11.10. Red Hat Certificate System is built from Dogtag and has the same API, but has not been tested. Dogtag 12, which is still in development, removes the version of the REST API that certdog uses, so it is not yet supported

* [Pre-Requisites](#pre-requisites)
* [Setting up Dogtag](#setting-up-dogtag)
* [Adding the issuer to certdog](#adding-the-issuer-to-certdog)
* [How Dogtag behaves](#how-dogtag-behaves)
* [Certificate Sync](#certificate-sync)
* [Errors](#errors)

## Pre-Requisites

* certdog must be able to reach the CA's HTTPS port that accepts client certificates, usually **8443**. If there is a firewall between them, allow the certdog server to connect to it
* You need Dogtag's ``pki`` command line, and to be able to run it as the CA's administrator (here ``caadmin``) and as an existing agent
* The certificate of the CA that issued the Dogtag server's TLS certificate (usually the Dogtag CA itself, ``ca_signing.crt``), unless certdog's trust store already trusts it

In the examples below, the CA is at ``https://ca.example.com:8443``. Use your own names

## Setting up Dogtag

certdog logs in to Dogtag as a Dogtag user in the **Certificate Manager Agents** group, with a client certificate. That user should be used for nothing else

### 1. A Key and Certificate for certdog

Issue certdog's certificate **through the CA** (not signed some other way). Dogtag looks up the record of the client certificate certdog logs in with before it revokes anything, and refuses revocations if it has no record of it. certdog's **Test Connection** warns if this is the case

```shell
# A client database for certdog's key, trusting the CA
pki -d ~/certdog-nss -c <db password> client-init
pki -d ~/certdog-nss -c <db password> nss-cert-import --cert ca_signing.crt --trust CT,C,C ca_signing

# Generate the key and request a certificate with the caUserCert profile. Note the Request ID
pki -d ~/certdog-nss -c <db password> -U https://ca.example.com:8443 \
    client-cert-request "uid=certdog,cn=certdog" --profile caUserCert

# As an agent, approve the request. Note the Certificate ID (the serial number)
pki -n <agent nickname> -U https://ca.example.com:8443 ca-cert-request-approve <request ID>

# Put the certificate with the key, and export both as a PKCS#12 file
pki -d ~/certdog-nss -c <db password> -U https://ca.example.com:8443 client-cert-import certdog --serial <serial>
pki -d ~/certdog-nss -c <db password> pkcs12-export --pkcs12 certdog.p12 --password <key store password> certdog
```

``certdog.p12`` is uploaded to certdog in the next steps. certdog needs the key store's password and the key's own password to be the same, as ``pki pkcs12-export`` makes them. Keep the file safe: it is certdog's login to your CA

### 2. A Dogtag User for certdog

Create the user, give it the certificate, and add it to the **Certificate Manager Agents** group:

```shell
pki -n caadmin -U https://ca.example.com:8443 ca-user-add certdog --full-name "certdog" --type agentType
pki -n caadmin -U https://ca.example.com:8443 ca-user-cert-add certdog --serial <serial>
pki -n caadmin -U https://ca.example.com:8443 ca-group-member-add "Certificate Manager Agents" certdog
```

### 3. A Credential in certdog

The key store's password is never typed into the issuer itself. From the menu, select **Users & Access**, **Credentials** and click **Add New Credential**

* For *Credential Type*, select **Password**
* Enter a name, e.g. *Dogtag agent key store*
* For the password, enter the key store's password from [step 1](#1-a-key-and-certificate-for-certdog)

Click **Add**. The credential is stored encrypted, and cannot be deleted while an issuer uses it. See [Credentials](credentials.html)

## Adding the Issuer to certdog

From the menu, select **Issuers & CAs**, **Certificate Issuers** and click **Add New Issuer**

Choose the **Dogtag PKI** card (under *Connect to an existing CA*) and click **Next**. Double clicking the card also goes straight to the form

Enter the details:

| Setting | Description |
| ------- | ----------- |
| **Name** | The name this issuer is known by in certdog. It can be anything you choose |
| **Dogtag CA address** | The CA's address, with the port that accepts client certificates, e.g. ``https://ca.example.com:8443``. certdog adds the path of the REST API itself |
| **Client key store** | The ``certdog.p12`` file from [step 1](#1-a-key-and-certificate-for-certdog). A JKS file also works. Once saved, the key store is never shown or sent back: the form says a file has been uploaded, and choosing another file replaces it |
| **Client key store password** | The Password credential from [step 3](#3-a-credential-in-certdog). Click **Add a credential** to open the Credentials page in a new tab |
| **Trusted certificates** | The certificate of the CA that issued the Dogtag server's TLS certificate (usually the Dogtag CA itself). Paste PEM, upload a file, or choose a CA certificate from certdog. Leave empty to use certdog's trust store |
| **Certificate profile** | The Dogtag profile requests are made with, e.g. ``caServerCert``. The profile decides what the certificates contain and how long they last. It must take a CSR |
| **Requests are approved by** | **certdog, at once** (the default) or **A Dogtag agent, in Dogtag**. See [Approving Requests](#approving-requests) |

Click **Test Connection**. certdog opens the key store, logs in to Dogtag, checks the user is an agent and that the CA has a record of its certificate, reads the CA's certificate and, once a profile is chosen, checks the profile takes a CSR. Each check that passed is listed, with any warnings. Nothing is saved by a test

When the test passes, the **Certificate profile** list is filled in with the CA's enabled profiles. The profile can also be typed in, or the list read again with **Get List**. Choose the profile and click **Test Connection** again to check it

<img src="./images/dogtag_issuer_connection.png" alt="The Dogtag PKI issuer form after Test Connection" style="zoom:50%;" />

Then complete the remaining settings:

* **Allow DN Requests** and **DN Restriction**: as for the other issuer types
* **Sync Certificates**: optional. See [Certificate Sync](#certificate-sync)
* **Authorise Teams**: the teams whose members may request from this issuer
* **Permitted CSR Generators**: the CSR Generators that may be used with this issuer for DN requests

Click **Add**. certdog logs in, checks the user is an agent and the profile takes a CSR, and reads the CA's certificate chain. The issuer is not saved if any check fails

As with any issuer, a team must be allowed to use it before its members can request from it

### With the API

The issuer can also be added with ``POST /admin/ca/connectors/dogtag/add``. Send the same body to ``POST /admin/ca/connectors/dogtag/test`` first to check it:

```shell
curl -X POST https://certdog.example.com/certdog/api/admin/ca/connectors/dogtag/add \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
    "caName": "Dogtag web",
    "dogtagUrl": "https://ca.example.com:8443",
    "authKeyStoreB64": "<certdog.p12, base64>",
    "authKeyStoreFilename": "certdog.p12",
    "authKeyStoreCredentialId": "<credential ID>",
    "trustedCertsPem": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n",
    "profileId": "caServerCert",
    "approvedBy": "certdog"
  }'
```

``approvedBy`` is ``certdog`` or ``dogtag``. The other setting is ``syncSettings``. ``GET /admin/ca/connectors`` lists every setting of each connector type. An issuer is updated with ``PATCH /admin/ca/connectors/dogtag/{id}/update``, sending only what changes: a key store that is not sent is kept. Listing, deleting and restoring use the usual ``/admin/ca`` endpoints. The key store is never returned: responses include ``authKeyStoreSet`` to say whether the issuer has one

## How Dogtag Behaves

### Approving Requests

Most Dogtag profiles hold each request for an agent to approve. **Requests are approved by** decides who does:

* **certdog, at once** (the default). certdog sends the request and approves it straight away, as the agent it logs in as, and the certificate is returned to the requester as usual. certdog's own workflows and approvals have already run by then, so approving again in Dogtag adds nothing
* **A Dogtag agent, in Dogtag**. The request waits in Dogtag's agent queue until one of your agents approves or rejects it. The requester sees *Pending CA Approval*, as for a Microsoft CA that holds a request. certdog checks the request every few minutes, records the certificate when it is issued, and tells the requester either way. The request is listed in the requester's **Approvals**, waiting at the Dogtag CA, with its Dogtag request ID

A profile that issues straight away (one that authenticates its requests) issues without an approval whichever is chosen

### The Certificate's Contents

certdog fills in the profile's request form with the CSR, and with the certdog user the certificate is for as the requestor (name and email), so Dogtag's records show who it was for. The profile decides the rest: the subject, the extensions and the validity. To change what certificates contain, use or create a different Dogtag profile

### Revoking

certdog revokes as the agent, with the reason chosen in certdog. Dogtag records the reason, and it appears in the CRL. Revoking a certificate that is already revoked in Dogtag succeeds

### CRLs and OCSP

Dogtag publishes CRLs and answers OCSP for the certificates it issues, as configured in Dogtag. To monitor them from certdog, add a [Revocation Monitor](revocation_monitor.html)

## Certificate Sync

With sync on, certdog keeps a copy of each certificate the issuer's CA certificate signed, at the interval chosen, and marks them revoked when Dogtag revokes them. Private keys are never read

To switch it on, edit the issuer and turn on **Sync Certificates**. The settings (**Sync Every**, **Team**, **Owner**, **Include**, **Issued After**, **Extra Info**, **Extra Emails** and **Track Expiry**) are the same as for an [EJBCA issuer](create_ejbca_issuer.html#certificate-sync). ``{serialNumber}`` and ``{caName}`` can be used in **Extra Info**. The owner must be a member of the team

<img src="./images/dogtag_issuer_sync.png" alt="The Sync Certificates settings" style="zoom:50%;" />

With sync on, **Test Connection** also checks that the CA's certificates can be searched

Click **View Sync Status** in the *Sync Certificates* section to see the totals, the recent runs, any failures by serial number and how many certificates are left to read while catching up. From there, **Sync Now** runs a sync within a few seconds, and **Re-sync...** considers again the certificates earlier runs left out (for example after changing **Include** or **Issued After**)

Things to know:

* **Every profile**. The sync reads every certificate the CA has issued, whichever profile issued it, not only those of the issuer's profile
* **Other CAs**. CA certificates, and certificates issued by another CA, are left out
* **Large CAs**. A run asks Dogtag for the CA's certificates 500 at a time, queues those certdog does not yet hold, and then reads the queue (8 at a time by default) over as many runs as needed. How many are read at once can be changed with ``certdog.connector.sync.read.threads`` in ``application.properties`` (default 8, at most 32)

See [Synchronising Certificates from AD CS](adcs_certificate_sync.html) for more on the status page, notifications and permissions, which work in the same way

## Errors

**Test Connection** and **Add** say what failed and what to check

### Dogtag did not accept certdog's client certificate as one of its users

The certificate in the key store has not been added to a Dogtag user. See [step 2](#2-a-dogtag-user-for-certdog)

### The user is not in the Certificate Manager Agents group

certdog logged in, but cannot approve requests or revoke certificates. Add the user to the group:

```shell
pki -n caadmin -U https://ca.example.com:8443 ca-group-member-add "Certificate Manager Agents" certdog
```

### Dogtag refused certdog's client certificate

Dogtag does not accept the certificate in the client key store: it was not issued by a CA Dogtag trusts. This
happens when the key store is from another Dogtag CA, or from before the CA was set up again (for example a test CA
created again: its users' key stores are new). Edit the issuer and upload the current key store with **Choose File**:
saving without choosing a file keeps the stored one

### certdog does not trust Dogtag's TLS certificate

Add the CA that issued the Dogtag server's TLS certificate to the issuer's **Trusted certificates**, or to certdog's own trust store with ``manage-certs trust add`` (see [Managing Certdog's Own Certificates](manage_certificates.html#trusting-a-ca)). 

### The host name in the address is not in Dogtag's TLS certificate

Use the host name the server's TLS certificate was issued for in the **Dogtag CA address**, and the port that accepts client certificates (usually 8443)

### The CA has no record of the client certificate

Shown as a warning by **Test Connection**, and as the reason a revocation failed. Dogtag looks up the record of certdog's own client certificate before it revokes anything. Issue certdog's certificate through the CA as in [step 1](#1-a-key-and-certificate-for-certdog), or add its record to the CA on the Dogtag server (``pki-server ca-cert-request-import``, then ``pki-server ca-cert-import``)

### The password does not open the key store

Check the credential holds the key store's password. If the key inside has a different password to the key store, export the key store again with one password
