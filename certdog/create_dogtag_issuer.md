---
layout: default
title: Create a Dogtag PKI Issuer
parent: Certificate Issuers
grand_parent: Certdog
keywords: ["Dogtag", "Dogtag PKI", "Red Hat Certificate System", "RHCS", "FreeIPA", "agent", "Certificate Manager Agents", "profile", "caServerCert", "caMLDSAServerCert", "ML-DSA", "connector"]
---

# Create a Dogtag PKI Issuer

> This feature is available from certdog 2.0

certdog can request certificates from, and revoke them in, a [Dogtag PKI](https://www.dogtagpki.org) Certificate Authority, through the CA's REST API. Each certdog issuer uses one of the CA's **certificate profiles**, such as ``caServerCert``

Most Dogtag profiles hold each request until a Dogtag *agent* approves it. certdog logs in to Dogtag as an agent, so it can approve each request itself as soon as it is made (certdog's own workflows and approvals have already run by then), or leave it for one of your Dogtag agents to approve in Dogtag. certdog can also keep a copy of the certificates the CA has issued, including those requested outside certdog (see [Certificate Sync](#certificate-sync))

Tested with Dogtag 11.10. Red Hat Certificate System is built from Dogtag and has the same API, but has not been tested

To configure certdog to request certificates from Dogtag, the following is required:

* certdog must be able to reach the CA's **HTTPS port that accepts client certificates**, usually **8443**. If there is a firewall between them, allow the certdog server to connect to that port
* A **client key store** for certdog
  * This holds the key and certificate of a **Dogtag user in the Certificate Manager Agents group**, issued by the Dogtag CA
  * This is the certificate certdog logs in to Dogtag with. It is a PKCS#12 (.p12) file. [Section 1](#1-create-certdogs-key-store-and-dogtag-user) below creates it
* The **certificate of the Dogtag CA** (``ca_signing.crt``), so that certdog trusts the Dogtag server's TLS certificate. Section 1 exports it too
* A **certificate profile** that takes a CSR, such as ``caServerCert`` (RSA keys) or ``caMLDSAServerCert`` (ML-DSA keys). See [Choosing the certificate profile](#choosing-the-certificate-profile)

Contents:

* [1. Create certdog's key store and Dogtag user](#1-create-certdogs-key-store-and-dogtag-user)
* [2. certdog configuration](#2-certdog-configuration)
* [How Dogtag behaves](#how-dogtag-behaves)
* [Certificate Sync](#certificate-sync)
* [Errors when setting up the issuer](#errors-when-setting-up-the-issuer)

---

## 1. Create certdog's Key Store and Dogtag User

These steps create a key and certificate for certdog, issued by your Dogtag CA, and a Dogtag user called ``certdog`` that logs in with that certificate and is a member of the **Certificate Manager Agents** group. At the end you will have two files to take to certdog: ``certdog.p12`` (certdog's key store) and ``ca_signing.crt`` (the CA's certificate)

If you are familiar with Dogtag, you can do this your own way: certdog needs a password protected PKCS#12 file holding the key and certificate of a Dogtag agent. Issue the certificate **through the Dogtag CA** (not signed some other way): Dogtag looks up its record before it revokes anything, and refuses revocations without it

### Where to Run the Commands

Run all the commands below **on the Dogtag server**, logged in as the user that installed Dogtag (usually ``root``)

This is because the Dogtag installer saved the CA administrator's key and certificate in that user's home folder, in ``~/.dogtag/pki-tomcat/ca_admin_cert.p12``. The commands use that administrator (``caadmin``, created by the installer) to approve certdog's certificate and to create certdog's user: the installer makes ``caadmin`` a member of both the **Administrators** and **Certificate Manager Agents** groups, so it can do both

### Values Used in the Commands

The commands contain the placeholders below. Replace each one (including the ``<`` and ``>``) with your own value

| Placeholder | What it is | Example |
| ----------- | ---------- | ------- |
| ``~/certdog-setup`` | A **new folder** that the ``pki`` command creates in your home folder to hold keys and certificates while you work through these steps. It is a *client database*: an NSS database, the format Dogtag's tools keep keys and certificates in. It is used only for these steps, and nothing else uses it. You can use any folder name | ``~/certdog-setup`` |
| ``<setup password>`` | A **new password you choose now**, to protect the ``~/certdog-setup`` folder. It is **not** Dogtag's database password, the directory server's password or the administrator's password | ``Setup.Pass.2026`` |
| ``<admin p12 password>`` | The password of ``~/.dogtag/pki-tomcat/ca_admin_cert.p12``. This is the ``pki_client_pkcs12_password`` value in the file Dogtag was installed with | |
| ``<admin nickname>`` | The name the administrator's certificate has in ``~/certdog-setup``. [Step 4](#step-4-find-the-administrators-nickname) shows it. With a default installation it is ``PKI Administrator for`` followed by the server's domain | ``PKI Administrator for example.com`` |
| ``https://ca.example.com:8443`` | Your **CA's address**: ``https://``, the server's full host name (as in the server's TLS certificate) and port ``8443`` | ``https://ca.example.com:8443`` |
| ``<request ID>`` | The ID Dogtag gives certdog's certificate request. [Step 5](#step-5-request-certdogs-certificate) shows it | ``0xa6277e3fbb51d4435e1a210232f397`` |
| ``<serial>`` | The serial number of certdog's certificate. [Step 6](#step-6-approve-the-request) shows it, as the *Certificate ID* | ``0xe128ed15b8a884bea0a626b13f1d6014`` |
| ``<key store password>`` | A **new password you choose now** for ``certdog.p12``. You will store it in a certdog credential in [section 2](#2-certdog-configuration) | |

### Step 1: Export the CA's Certificate

Run the following command. It saves the Dogtag CA's certificate to ``ca_signing.crt`` in the current folder. You need this file in step 2, and later in certdog

```shell
pki-server cert-export ca_signing --cert-file ca_signing.crt
```

### Step 2: Create the Setup Folder

Run the following commands. The first creates the ``~/certdog-setup`` folder, protected by ``<setup password>``. The second adds the CA's certificate to it as trusted, so that the ``pki`` command trusts the Dogtag server when it connects to it

```shell
pki -d ~/certdog-setup -c <setup password> client-init
pki -d ~/certdog-setup -c <setup password> nss-cert-import --cert ca_signing.crt --trust CT,C,C ca_signing
```

### Step 3: Add the Administrator's Certificate

Run the following command. It adds the administrator's key and certificate (saved by the Dogtag installer) to the setup folder, so the following steps can act as the administrator

```shell
pki -d ~/certdog-setup -c <setup password> pkcs12-import --pkcs12 ~/.dogtag/pki-tomcat/ca_admin_cert.p12 --password <admin p12 password>
```

### Step 4: Find the Administrator's Nickname

Run the following command. It lists the certificates in the setup folder:

```shell
pki -d ~/certdog-setup -c <setup password> nss-cert-find
```

Find the certificate whose *Subject DN* contains ``UID=caadmin``. Its **Nickname** is the ``<admin nickname>`` used in the following steps. For example:

```
  Nickname: ca_signing
  Subject DN: CN=CA Signing Certificate
  ...
  Nickname: PKI Administrator for example.com
  Subject DN: UID=caadmin,CN=PKI Administrator
```

Here the ``<admin nickname>`` is ``PKI Administrator for example.com``. As it contains spaces, keep the quotes around it in the commands below

### Step 5: Request certdog's Certificate

Run the following commands. The first generates a key for certdog in the setup folder, and a certificate request (``certdog.csr``) for it. The second sends the request to the CA, with the ``caUserCert`` profile (Dogtag's profile for user certificates)

```shell
pki -d ~/certdog-setup -c <setup password> nss-cert-request --subject "UID=certdog,CN=certdog" --csr certdog.csr
pki -d ~/certdog-setup -c <setup password> -U https://ca.example.com:8443 ca-cert-request-submit --profile caUserCert --csr-file certdog.csr
```

The second command shows the request, waiting for an agent to approve it. Note its **Request ID**:

```
  Request ID: 0xa6277e3fbb51d4435e1a210232f397
  Type: enrollment
  Request Status: pending
```

### Step 6: Approve the Request

Run the following command. It approves the request as the administrator (who is an agent). ``--force`` approves it without asking you to review it first

```shell
pki -d ~/certdog-setup -c <setup password> -U https://ca.example.com:8443 -n "<admin nickname>" ca-cert-request-approve <request ID> --force
```

The request is now complete. Note the **Certificate ID**: this is the ``<serial>`` of certdog's certificate

```
  Request Status: complete
  Certificate ID: 0xe128ed15b8a884bea0a626b13f1d6014
```

### Step 7: Put the Certificate with certdog's Key

Run the following commands. The first downloads certdog's new certificate from the CA. The second adds it to the setup folder, where it is matched with the key generated in step 5, under the name ``certdog``

```shell
pki -d ~/certdog-setup -c <setup password> -U https://ca.example.com:8443 ca-cert-export <serial> --output-file certdog.crt
pki -d ~/certdog-setup -c <setup password> nss-cert-import --cert certdog.crt certdog
```

### Step 8: Create certdog's Dogtag User

Run the following commands, as the administrator. They create a Dogtag user called ``certdog``, give it certdog's certificate (so it can log in with it), and add it to the **Certificate Manager Agents** group (so it can approve requests and revoke certificates)

```shell
pki -d ~/certdog-setup -c <setup password> -U https://ca.example.com:8443 -n "<admin nickname>" ca-user-add certdog --full-name "certdog" --type agentType
pki -d ~/certdog-setup -c <setup password> -U https://ca.example.com:8443 -n "<admin nickname>" ca-user-cert-add certdog --serial <serial>
pki -d ~/certdog-setup -c <setup password> -U https://ca.example.com:8443 -n "<admin nickname>" ca-group-member-add "Certificate Manager Agents" certdog
```

Each command confirms what it did: *Added user "certdog"*, *Added certificate ...* and *Added group member "certdog"*

Use this user for certdog only, not for people

### Step 9: Check certdog's Login

Run the following command. It lists one certificate request, logged in as ``certdog``. If it lists one, certdog's certificate and user work, and the user is an agent

```shell
pki -d ~/certdog-setup -c <setup password> -U https://ca.example.com:8443 -n certdog ca-cert-request-find --size 1
```

### Step 10: Export certdog's Key Store

Run the following command. It saves certdog's key and certificate to ``certdog.p12``, protected by ``<key store password>``

```shell
pki -d ~/certdog-setup -c <setup password> pkcs12-export --pkcs12 certdog.p12 --password <key store password> certdog
```

Copy ``certdog.p12`` and ``ca_signing.crt`` to a computer from which you will configure certdog

``certdog.p12`` is certdog's login to your CA: anyone who has it and its password can approve requests and revoke certificates in Dogtag. Keep it safe, and delete the copies you no longer need. Once certdog is configured, the ``~/certdog-setup`` folder and ``certdog.csr`` and ``certdog.crt`` are no longer needed, and can be deleted

---

## 2. certdog Configuration

Before starting this, ensure you have the following:

* The **CA's address**, e.g. ``https://ca.example.com:8443``
  * Only the address is needed: certdog adds the path of the REST API (``/ca/rest``) itself
* The **client key store** (``certdog.p12``) and its password, from [step 10](#step-10-export-certdogs-key-store)
* The **CA's certificate** (``ca_signing.crt``), from [step 1](#step-1-export-the-cas-certificate)

The certificate profile can be chosen from a list once certdog has connected to Dogtag

### Set the Credential

First, store the client key store's password as a credential. Credentials are password stores that are referenced by a name

From the certdog menu, select **Users & Access** > **Credentials** and select **Add New Credential**

For *Credential Type*, select **Password**

Choose a name, e.g. *Dogtag certdog key store*, then enter the password. This is the ``<key store password>`` you chose in [step 10](#step-10-export-certdogs-key-store)

Click **Add**. The credential is stored encrypted, and cannot be deleted while an issuer uses it. See [Credentials](credentials.html)

### Configure the Dogtag Issuer

From the certdog menu, select **Issuers & CAs** > **Certificate Issuers** and select **Add New Issuer**

Choose the **Dogtag PKI** card and click **Next**

<img src="./images/dogtag_issuer_type.png" alt="Choosing the Dogtag PKI card" style="zoom:50%;" />

Enter the details as follows:

* **Name**: This is the name you will refer to this issuer by. It has nothing to do with what has been configured in Dogtag and can be a name of your choice
* **Dogtag CA address**: The CA's address and port, e.g. ``https://ca.example.com:8443``
* **Client key store**: Click **Choose File** and browse to ``certdog.p12``
* **Client key store password**: Select the credential created in *Set the Credential* above. Click **Add a credential** to open the Credentials page in a new tab, if you have not created it yet
* **Trusted certificates**: Add the CA's certificate: click **Add certificates**, choose **Upload file** and browse to ``ca_signing.crt``, then click **Done**. It can also be pasted (**Paste PEM**) or chosen from the CA certificates certdog holds (**From certdog**). This is only needed if certdog's own trust store does not already trust the Dogtag server's TLS certificate

Click **Test Connection**. certdog opens the client key store, connects to Dogtag, logs in, and checks that the user is an agent and that the CA has a record of its certificate. Each check is listed, with a warning or error saying what to change if one fails (see [Errors when setting up the issuer](#errors-when-setting-up-the-issuer))

When the test passes, the **Certificate profile** list is filled in with the CA's enabled profiles. Then choose:

* **Certificate profile**: The Dogtag profile certdog requests certificates with, e.g. ``caServerCert``. See [Choosing the certificate profile](#choosing-the-certificate-profile). Click **Get List** to fetch the list again
* **Requests are approved by**: **certdog, at once** (the default) or **A Dogtag agent, in Dogtag**. See [Approving requests](#approving-requests)

Click **Test Connection** again, to check the profile as well

<img src="./images/dogtag_issuer_connection.png" alt="The Dogtag PKI issuer form after Test Connection, with the profile chosen" style="zoom:50%;" />

Then complete the remaining settings:

* **Allow DN Requests** and **DN Restriction**: If you wish to restrict the DNs from certdog (this can also be done with the Dogtag profile), select the *DN Restriction* here
* **Sync Certificates**: Optional. See [Certificate Sync](#certificate-sync)
* **Authorise Teams**: Add the Team(s) whose members will have access to this issuer. Type part of a team's name to search, then click it to add it, or tick **Select All**
* **Permitted CSR Generators**: Add the CSR Generators that may be used with this issuer for DN requests, in the same way. Their key type must be one the profile accepts (e.g. an RSA generator for ``caServerCert``, an ML-DSA generator for ``caMLDSAServerCert``)

Click **Add**. certdog logs in, checks the user is an agent and the profile takes a CSR, and reads the CA's certificate chain from Dogtag. The issuer is not saved if any check fails

It is then listed under **Issuers & CAs** > **Certificate Issuers**. Click it to see its connection settings and certificate sync

<img src="./images/dogtag_issuer_list.png" alt="The new Dogtag issuer in the list of certificate issuers, opened" style="zoom:50%;" />

To change the issuer later, click **View/Edit**. The client key store is never shown again: the form says a file has been uploaded. To replace it (for example when certdog's certificate is renewed), click **Choose File** and choose the new file. Saving without choosing a file keeps the stored key store

### Choosing the Certificate Profile

The profile decides which keys Dogtag accepts and what the certificates contain (subject, extensions and validity). Dogtag includes, for example:

| Profile | For |
| ------- | --- |
| ``caServerCert`` | Server (TLS) certificates with **RSA** keys |
| ``caMLDSAServerCert`` | Server certificates with **ML-DSA** keys (ML-DSA-44, -65 or -87) |

An issuer has one profile, and the profile refuses keys of another type (Dogtag says *Key Type RSA Not Matched*). To offer both RSA and ML-DSA certificates, add **two issuers**, one with each profile, using the same address, key store and credential. Users then choose the issuer for the key type they need

The profile must take a CSR (it has a *Certificate Request Input*). **Test Connection** checks this. Profiles for CMC requests, such as ``caCMCserverCert``, do not

The certificates are signed with the CA's own key, whatever the profile. For a fully post-quantum chain, the Dogtag CA itself must have an ML-DSA key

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

---

## How Dogtag Behaves

### Approving Requests

Most Dogtag profiles hold each request for an agent to approve. **Requests are approved by** decides who does:

* **certdog, at once** (the default). certdog sends the request and approves it straight away, as the agent it logs in as, and the certificate is returned to the requester as usual. certdog's own workflows and approvals have already run by then, so approving again in Dogtag adds nothing
* **A Dogtag agent, in Dogtag**. The request waits in Dogtag's agent queue until one of your agents approves or rejects it. The requester sees *Pending CA Approval*, as for a Microsoft CA that holds a request. certdog checks the request every few minutes, records the certificate when it is issued, and tells the requester either way. The request is listed in the requester's **Approvals**, waiting at the Dogtag CA, with its Dogtag request ID

A profile that issues straight away (one that authenticates its requests) issues without an approval whichever is chosen

### The Certificate's Contents

certdog fills in the profile's request form with the CSR, and with the certdog user the certificate is for as the requestor (name and email), so Dogtag's records show who it was for. The profile decides the rest. To change what certificates contain, use or create a different Dogtag profile

### Revoking

certdog revokes as the agent, with the reason chosen in certdog. Dogtag records the reason, and it appears in the CRL. Revoking a certificate that is already revoked in Dogtag succeeds

### CRLs and OCSP

Dogtag publishes CRLs and answers OCSP for the certificates it issues, as configured in Dogtag. To monitor them from certdog, add a [Revocation Monitor](revocation_monitor.html)

### Renewing certdog's Own Certificate

certdog's certificate (in ``certdog.p12``) expires like any other: with ``caUserCert`` usually after 6 months. **Test Connection** warns 30 days before. To renew it, repeat steps 5 to 7 and 10 of [section 1](#1-create-certdogs-key-store-and-dogtag-user) (you can reuse the setup folder, or create a new one with steps 1 to 4), add the new certificate to the user with ``ca-user-cert-add`` as in step 8, then upload the new ``certdog.p12`` to the issuer

---

## Certificate Sync

certdog can keep a copy of the certificates the CA has issued, including those requested outside certdog, so they can be found and their expiry tracked in certdog. Private keys are never read

To switch it on, edit the issuer and turn on **Sync Certificates**. The settings (**Sync Every**, **Team**, **Owner**, **Include**, **Issued After**, **Extra Info**, **Extra Emails** and **Track Expiry**) are the same as for an [EJBCA issuer](create_ejbca_issuer.html#certificate-sync). ``{serialNumber}`` and ``{caName}`` can be used in **Extra Info**. The owner must be a member of the team

<img src="./images/dogtag_issuer_sync.png" alt="The Sync Certificates settings" style="zoom:50%;" />

With sync on, **Test Connection** also checks that the CA's certificates can be searched

Click **View Sync Status** in the *Sync Certificates* section (or in the issuer's details on the Certificate Issuers page) to see the totals, the recent runs, any failures by serial number and how many certificates are left to read while catching up. From there, **Sync Now** runs a sync within a few seconds, and **Re-sync...** considers again the certificates earlier runs left out (for example after changing **Include** or **Issued After**)

Things to know:

* **Every profile**. The sync reads every certificate the CA has issued, whichever profile issued it, not only those of the issuer's profile
* **Other CAs**. CA certificates, and certificates issued by another CA, are left out
* **Large CAs**. A run asks Dogtag for the CA's certificates 500 at a time, queues those certdog does not yet hold, and then reads the queue (8 at a time by default) over as many runs as needed. How many are read at once can be changed with ``certdog.connector.sync.read.threads`` in ``application.properties`` (default 8, at most 32)

See [Synchronising Certificates from AD CS](adcs_certificate_sync.html) for more on the status page, notifications and permissions, which work in the same way

---

## Errors when Setting up the Issuer

**Test Connection** and **Add** say what failed and what to check. The most common are below

### Dogtag refused certdog's client certificate

```
Dogtag at https://ca.example.com:8443 could not be reached: the TLS connection failed (Received fatal alert: unknown_ca). Dogtag refused certdog's client certificate ...
```

Dogtag does not accept the certificate in the client key store: it was not issued by a CA Dogtag trusts. This happens when the key store is from another Dogtag CA, or from before the CA was set up again (its users' key stores are then new). Edit the issuer and upload the current key store with **Choose File**: saving without choosing a file keeps the stored one

### certdog does not trust Dogtag's TLS certificate

```
... the TLS connection failed (PKIX path building failed ...). certdog does not trust Dogtag's TLS certificate ...
```

Add the CA's certificate (``ca_signing.crt``, from [step 1](#step-1-export-the-cas-certificate)) to the issuer's **Trusted certificates**. Alternatively, add it to certdog's own trust store with ``manage-certs trust add`` (see [Managing Certdog's Own Certificates](manage_certificates.html#trusting-a-ca)). If the CA has been set up again, its certificate is new

### The host name in the address is not in Dogtag's TLS certificate

Use, in the **Dogtag CA address**, the host name the server's TLS certificate was issued for, and the port that accepts client certificates (usually 8443). To see the server's TLS certificate, run this from the certdog server:

```bash
openssl s_client -connect ca.example.com:8443 -showcerts
```

### Dogtag did not accept certdog's client certificate as one of its users

The TLS connection worked, but no Dogtag user has this certificate. Check the key store is the one from [section 1](#1-create-certdogs-key-store-and-dogtag-user), and that step 8 added the certificate to the user (``ca-user-cert-add``)

### The user is not in the Certificate Manager Agents group

certdog logged in, but cannot approve requests or revoke certificates. Add the user to the group, as in [step 8](#step-8-create-certdogs-dogtag-user):

```shell
pki -d ~/certdog-setup -c <setup password> -U https://ca.example.com:8443 -n "<admin nickname>" ca-group-member-add "Certificate Manager Agents" certdog
```

### The CA has no record of the client certificate

Shown as a warning by **Test Connection**, and as the reason a revocation failed. Dogtag looks up the record of certdog's own client certificate before it revokes anything. This happens when certdog's certificate was not issued through the CA. Create the key store as in [section 1](#1-create-certdogs-key-store-and-dogtag-user), or add the certificate's record to the CA on the Dogtag server (``pki-server ca-cert-request-import``, then ``pki-server ca-cert-import``)

### The password does not open the key store

Check the credential holds the key store's password (the ``<key store password>`` from step 10). If the key inside has a different password to the key store, export the key store again with one password, as in step 10

## Errors when Requesting Certificates

### Key Type RSA Not Matched

```
Dogtag refused the request: Key Type RSA Not Matched
```

The CSR's key is of a type the issuer's profile does not accept, for example an ML-DSA key sent to ``caServerCert``, which accepts RSA keys only. Use an issuer whose profile accepts that key type (e.g. ``caMLDSAServerCert`` for ML-DSA). See [Choosing the certificate profile](#choosing-the-certificate-profile)
