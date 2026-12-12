---
layout: default
title: Create a HashiCorp Vault Issuer
parent: Certificate Issuers
grand_parent: Certdog
keywords: ["HashiCorp", "Vault", "OpenBao", "PKI secrets engine", "AppRole", "connector"]
---

# Create a HashiCorp Vault Issuer

> This feature is available from certdog 2.0

certdog can request certificates from, and revoke them in, the [PKI secrets engine](https://developer.hashicorp.com/vault/docs/secrets/pki) of HashiCorp Vault. Each certdog issuer uses one **role** in one PKI mount, and optionally one named **issuer** in that mount

Vault signs each request straight away, within the limits its role sets, so requests never wait. certdog can also keep a copy of the certificates the issuer's CA has signed, including those requested outside certdog (see [Certificate Sync](#certificate-sync))

Tested with Vault 2.2.2. OpenBao uses the same API, but has not been tested

* [Setting up Vault](#setting-up-vault)
* [Adding the issuer to certdog](#adding-the-issuer-to-certdog)
* [How Vault behaves](#how-vault-behaves)
* [Certificate Sync](#certificate-sync)
* [Errors](#errors)

## Setting up Vault

These steps assume an intermediate CA mounted at ``pki_int`` with a role named ``web``. Use your own names

### 1. A Policy for certdog

Allow only what certdog uses:

```hcl
# Sign CSRs with the role (both forms: the second is used when an issuer is chosen)
path "pki_int/sign/web"          { capabilities = ["update"] }
path "pki_int/issuer/+/sign/web" { capabilities = ["update"] }

# Revoke certificates
path "pki_int/revoke"            { capabilities = ["update"] }

# Read the role and the CA certificates, and list them for certdog's form
path "pki_int/roles"             { capabilities = ["list"] }
path "pki_int/roles/web"         { capabilities = ["read"] }
path "pki_int/issuers"           { capabilities = ["list"] }
path "pki_int/issuer/+/json"     { capabilities = ["read"] }

# Lets certdog's connection test check this policy
path "sys/capabilities-self"     { capabilities = ["update"] }

# Certificate sync only: list and read the mount's certificates
path "pki_int/certs"             { capabilities = ["list"] }
path "pki_int/certs/revoked"     { capabilities = ["list"] }
path "pki_int/cert/*"            { capabilities = ["read"] }
```

```shell
vault policy write certdog certdog.hcl
```

To keep the CSR's whole subject (see [The Certificate's Subject](#the-certificates-subject)), also allow ``update`` on ``pki_int/sign-verbatim/web`` and ``pki_int/issuer/+/sign-verbatim/web``

Use ``pki_int/issuer/+/json``, not ``pki_int/issuer/*``. Vault applies the most specific matching rule, and ``issuer/*`` would override the signing rule for ``issuer/+/sign/web``

### 2. An AppRole for certdog

AppRole is the recommended way for an application to log in to Vault. A token also works, but it expires and must then be replaced in certdog

```shell
vault auth enable approle      # if it is not enabled already
vault write auth/approle/role/certdog token_policies=certdog token_ttl=20m
vault read -field=role_id auth/approle/role/certdog/role-id
vault write -f -field=secret_id auth/approle/role/certdog/secret-id
```

certdog logs in again for each operation, so a short ``token_ttl`` is fine. If the secret ID has a ``secret_id_ttl``, put a new one in certdog's credential before it expires

The **role ID** is entered on the issuer: Vault treats it as an identifier, like a username, rather than a secret. The **secret ID** is the secret, and is kept in a certdog credential

### 3. A Credential in certdog

Secrets are never typed into the issuer itself. From the menu, select **Users & Access**, **Credentials** and click **Add New Credential**

* For *Credential Type*, select **Password**
* Enter a name, e.g. *Vault AppRole secret ID*
* For the password, enter the AppRole's **secret ID** (or the **token**, if certdog will log in with a token)

Click **Add**. The credential is stored encrypted, and cannot be deleted while an issuer uses it. See [Credentials](credentials.html)

A *Username Password* credential is not used: its username must be a Windows account

## Adding the Issuer to certdog

From the menu, select **Issuers & CAs**, **Certificate Issuers** and click **Add New Issuer**

Choose the **HashiCorp Vault** card (under *Connect to an existing CA*) and click **Next**. Double clicking the card also goes straight to the form

Enter the details:

| Setting | Description |
| ------- | ----------- |
| **Name** | The name this issuer is known by in certdog. It can be anything you choose |
| **Vault address** | Vault's address, e.g. ``https://vault.example.com:8200`` |
| **Namespace** | Vault Enterprise or HCP Vault only: the namespace the PKI mount is in. Leave empty otherwise |
| **Trusted certificates** | The CA certificates that may sign Vault's TLS certificate. Paste PEM, upload a file, or choose a CA certificate from certdog. Leave empty to use certdog's trust store |
| **Log in with** | **AppRole** (recommended) or **Token** |
| **AppRole role ID** | AppRole only. The role ID from [step 2](#2-an-approle-for-certdog) |
| **Credential** | The Password credential from [step 3](#3-a-credential-in-certdog). Click **Add a credential** to open the Credentials page in a new tab |
| **AppRole mount path** | AppRole only. Where the AppRole auth method is mounted. Default ``approle`` |
| **PKI mount path** | Where the PKI secrets engine is mounted, e.g. ``pki`` or ``pki_int`` |
| **Role** | The PKI role requests are signed with. It sets the domains, key types and lifetimes Vault allows |
| **Issuer** | Optional. The issuer in the mount that signs certificates. Leave empty for the mount's default issuer |
| **Keep the CSR's subject (sign-verbatim)** | See [The Certificate's Subject](#the-certificates-subject). Off by default |
| **Certificate lifetime** | Optional. As Vault writes durations, e.g. ``720h`` for 30 days. Leave empty for the role's default. Vault will not exceed the role's maximum |

The **Role** and **Issuer** can be typed in, or chosen from a list: click **Get List** beside them to read the roles and issuers from Vault

Click **Test Connection**. certdog logs in, checks the policy, the role and the issuer, and reads the CA certificates. Each check that passed is listed, with any warnings (for example, that Vault takes the rest of the subject from the role). Nothing is saved by a test

<img src="./images/vault_issuer_connection.png" alt="The HashiCorp Vault issuer form after Test Connection" style="zoom:50%;" />

Then complete the remaining settings:

* **Allow DN Requests** and **DN Restriction**: as for the other issuer types
* **Sync Certificates**: optional. See [Certificate Sync](#certificate-sync)
* **Authorise Teams**: the teams whose members may request from this issuer
* **Permitted CSR Generators**: the CSR Generators that may be used with this issuer for DN requests

Click **Add**. certdog logs in, checks the role exists and reads the CA certificate chain from Vault. The issuer is not saved if any check fails

As with any issuer, a team must be allowed to use it before its members can request from it

### With the API

The issuer can also be added with ``POST /admin/ca/connectors/vault/add``. Send the same body to ``POST /admin/ca/connectors/vault/test`` first to check it:

```shell
curl -X POST https://certdog.example.com/certdog/api/admin/ca/connectors/vault/add \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" -d '{
    "caName": "Vault web",
    "vaultUrl": "https://vault.example.com:8200",
    "authMethod": "approle",
    "appRoleRoleId": "<role ID>",
    "credentialId": "<credential ID>",
    "mountPath": "pki_int",
    "roleName": "web"
  }'
```

The other settings are ``namespace``, ``trustedCertsPem``, ``appRoleMountPath``, ``issuerRef``, ``signVerbatim``, ``ttl`` and ``syncSettings``. ``GET /admin/ca/connectors`` lists every setting of each connector type. An issuer is updated with ``PATCH /admin/ca/connectors/vault/{id}/update``, sending only what changes. Listing, deleting and restoring use the usual ``/admin/ca`` endpoints

## How Vault Behaves

### The Certificate's Subject

By default (**Keep the CSR's subject** off), Vault uses only the CN and the SANs from the CSR. The rest of the subject (O, OU, C and so on) comes from the role's settings, and is empty if the role sets none. Vault also enforces the role's rules: allowed domains, key types and lifetimes. The connection test warns about this

With **Keep the CSR's subject** on, the certificate's subject is exactly the CSR's, in the CSR's order, but Vault does not check the role's domain rules. The policy must allow the ``sign-verbatim`` paths

### Revoking

certdog sends Vault the certificate itself. This works even with ``no_store`` roles, where Vault does not keep the certificates it issues. If certdog has only the serial number, it sends that, which needs the certificate to be stored in Vault

Vault does not record a revocation reason, so the reason chosen in certdog is kept only in certdog. Revoking a certificate that is already revoked succeeds

### CRLs and OCSP

Vault publishes the CRL and answers OCSP for the certificates it issues. If the role's issuer has CRL distribution points or OCSP servers configured (``pki_int/config/urls``), they appear in the certificates

To monitor Vault's CRL from certdog, add a [Revocation Monitor](revocation_monitor.html) for ``https://vault.example.com:8200/v1/pki_int/crl``

## Certificate Sync

With sync on, certdog keeps a copy of each certificate the issuer's CA certificate signed that Vault stores in the mount, at the interval chosen, and marks them revoked when Vault revokes them. Private keys are never read

To switch it on, edit the issuer and turn on **Sync Certificates**. The settings (**Sync Every**, **Team**, **Owner**, **Include**, **Issued After**, **Extra Info**, **Extra Emails** and **Track Expiry**) are the same as for an [EJBCA issuer](create_ejbca_issuer.html#certificate-sync). ``{serialNumber}`` and ``{caName}`` can be used in **Extra Info**. The owner must be a member of the team

<img src="./images/vault_issuer_sync.png" alt="The Sync Certificates settings" style="zoom:50%;" />

With sync on, **Test Connection** also checks that the policy allows the sync paths shown in [step 1](#1-a-policy-for-certdog)

Click **View Sync Status** in the *Sync Certificates* section to see the totals, the recent runs (listed, new to certdog, read, imported, revocations, left out and failed), any failures by serial number and how many certificates are left to read while catching up. From there, **Sync Now** runs a sync within a few seconds, and **Re-sync...** considers again the certificates earlier runs left out (for example after changing **Include** or **Issued After**)

<img src="./images/vault_sync_status.png" alt="The sync status of a Vault issuer" style="zoom:50%;" />

Things to know:

* **Every role**. Vault does not record which role issued a certificate, so the sync reads all the certificates the issuer's CA signed in the mount, whichever role signed them
* **Other issuers**. Certificates signed by another issuer in the same mount, and the CA certificates themselves, are left out
* **``no_store`` roles**. Vault does not keep the certificates these roles issue, so the sync cannot find them. Certificates certdog requested itself are held already
* **Large mounts**. Vault lists all of a mount's certificates at once and returns certificates one at a time. A run lists the mount once, queues the certificates certdog does not yet hold, and then reads the queue (8 at a time by default) over as many runs as needed. In testing, the first sync of 1 million certificates took about 1 hour 26 minutes, and later syncs with nothing new about 15 seconds. Run ``vault write pki_int/tidy tidy_cert_store=true`` from time to time to remove expired certificates from Vault's list

How many certificates are read at once can be changed with ``certdog.connector.sync.read.threads`` in ``application.properties`` (default 8, at most 32). More helps when Vault is slow to answer each read, and puts more load on it

See [Synchronising Certificates from AD CS](adcs_certificate_sync.html) for more on the status page, notifications and permissions, which work in the same way

## Errors

**Test Connection** and **Add** say what failed and what to check

### permission denied

Vault answers ``permission denied`` for any path the policy does not allow, **including when the role named does not exist**, because Vault does not reveal what exists to a token that cannot read it. If certdog reports this for a role that does exist, check the policy in [step 1](#1-a-policy-for-certdog)

### certdog does not trust Vault's TLS certificate

Add the CA that issued Vault's TLS certificate to the issuer's **Trusted certificates**, or to certdog's own trust store with ``manage-certs trust add`` (see [Managing Certdog's Own Certificates](manage_certificates.html#trusting-a-ca))

### The login fails

Check the **AppRole role ID**, and that the credential holds a secret ID (or token) that has not expired. If the AppRole is not mounted at ``approle``, set the **AppRole mount path**
