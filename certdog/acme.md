---
layout: default
title: ACME
parent: Protocols
grand_parent: Certdog
keywords: ["Let's Encrypt", "automatic renewal"]
---

# ACME

> This feature is available from certdog 1.16

Certdog supports the ACME protocol ([RFC8555](https://datatracker.ietf.org/doc/html/rfc8555)) including External Account Binding (EAB)

Multiple ACME end points can be created - each with a different configuration. This allows for multiple setups that may provide different certificate types from different CAs

## Configuration

From the menu, select **Interfaces** and then choose **ACME**

Click **Add New ACME Service**:

<img src="./images/acme_add_service.png" alt="Create a New ACME Service" style="zoom:40%;" />

* **Service Name**.  Enter a name. This can be anything to identify the service to the administrators. End users will not see this value
* **Enabled**. This enables the service.  If this is un-checked clients will receive an error indicating that the service is disabled
* **Base URL**. This will be pre-populated using the servers [System URL](post-Installation.html#set-the-system-url). If that value has not been set or you need to alter this value (e.g. if the URL that clients will access uses a DNS address or goes via some load-balancer etc.), then update it here. Click **Use system URL** to set it back to the System URL
* **Alias**. This is what will define the specific Directory URL for this service, that clients will initially target. It is simply appended to the URL to make it unique. It may contain only letters and numbers (no spaces, hyphens or other characters)
* **Directory URL**. This is value will be calculated from the Base URL and Alias. This is the value should be provided to clients
* **Local Certificate Issuer**. Choose from the drop down, the issuer from where certificates targeting this service should be issued  from
* **Certdog API URL**. This will be pre-populated (the System URL with ``/api`` added) but should be the URL to the certdog API that will provide the certificates. If certdog is clustered then this may be different to what is automatically populated and should be updated manually. Click **Use system URL** to set it back to the System URL with ``/api`` added
* **Auto Generate Credentials**. If this is checked (the default), then a new user and team will be created, dedicated for this ACME service. All certificates issued from the service will be associated with this user and team. If this is unchecked then the Certdog Team ID and Certdog User ID fields will be made available and you can enter the values for an existing user and team. The created team is given the built-in *ACME Service* role. If you use an existing team, it must have a role that permits the calls the ACME service makes (e.g. the *ACME Service* role). For certificates to record the user an EAB key was created for, that role must also have **Act On Behalf Of Others** switched on, as the *ACME Service* role does (see [Certificates Requested On Behalf Of the EAB User](#certificates-requested-on-behalf-of-the-eab-user)). See [Service Roles](roles.html#service-roles)
* **Allow http-01 Challenges**. If checked allows the http-01 ACME challenge. Where the client will host a file containing the challenge that the server (certdog) then checks
* **Allow dns-01 Challenges**. If checked allows the dns-01 ACME challenge. This is where the challenge must be added as a DNS Record for the domain, which the server (certdog) will check
* **Block Validation to Private Addresses**. If checked, http-01 challenges will not be validated against hosts that resolve to a private IP address (e.g. 10.x.x.x, 172.16.x.x - 172.31.x.x, 192.168.x.x, 100.64.x.x - 100.127.x.x or IPv6 unique local addresses). Check this for services that should only issue certificates for publicly reachable hosts. Leave unchecked (the default) if the service issues certificates for internal hosts. Loopback (e.g. 127.0.0.1) and link-local (e.g. 169.254.x.x) addresses are always blocked, whether or not this is checked
* **Check CAA Records**. If checked, before a certificate is issued certdog looks up the DNS CAA (Certification Authority Authorization) records for each requested domain. If CAA records exist and none of them authorise one of the **CAA Identities** below, the certificate is not issued and the client receives a `caa` error. Domains with no CAA records are not affected. This is unchecked by default
* **CAA Identities**. Shown when **Check CAA Records** is checked, and at least one value is required. Enter the domain name(s) that identify this service in CAA records, separated by commas (e.g. `certdog.example.com`). A domain owner then permits this service to issue for their domain by adding a matching CAA record, e.g. `example.com. CAA 0 issue "certdog.example.com"` (or `issuewild` for wildcard certificates). While CAA checking is enabled, these values are also included in the `caaIdentities` entry within the meta section of the Directory URL
* **Terms of Service (Optional)**. When a client calls the Directory URL, this value will be included in the termsOfService entry within the meta section. Users should confirm that they will adhere to these terms of service
* **Website (Optional)**. When a client calls the Directory URL, this value will be included in the website entry within the meta section
* **External Account Binding Required**. If this is checked, then clients must be provided with a MAC Key and Key Identifier (KID) and MAC Key before ACME account creation. Clients must provide these details in order to be provided with an ACME account on the server. If this is not checked, then any client (that can reach the Directory URL) will be able to obtain an ACME account. In either case all clients must satisfy the challenges to confirm domain ownership
* **Order Expiry (Seconds)**. When a client places an order, they must satisfy all challenges and collected their certificate within this timeframe
* **Authorization Expiry (Seconds)**. The client must satisfy all challenges included in the authorization within this timeframe
* **NONCE Expiry (Seconds)**. A new NONCE is generated for each call. If the client does not make another call within this timeframe the request for that command will be rejected. If they have the logic, clients can request a new NONCE at this point
* **NONCE Bytes**. The number of bytes to use for the NONCE. The NONCE is a value that is provided by the server and simply replayed by the client
* **Challenge Bytes**. The number of bytes to use for the challenge. This is the value that the client must host (for http-01 challenges) or set as a TXT record in their DNS
* **Log Protected Section of Payload**. The text logs will log every message received and returned. If this is not checked, the protected part of the message will not be logged. The Protected section contains public key data, the account identifier (key ID), algorithm used, URLs and NONCE values. It does not contain any passwords or private keys
* **Enforce Strict Payload**. According to RFC8555, the payload should be empty for certain requests (such as get-challenge), some ACME clients do not adhere to this (including certbot). If this option is checked it will reject requests that do not contain an empty payload. Leave unchecked for clients that do not strictly adhere to the RFC

Click **Add**

If all has been created correctly, you should be able to open a Browser and navigate to the Directory URL. You should see JSON returned similar to the following:

```json
{
  "keyChange": "https://acme1.certdog.com/certdog/acme/alias1/key-change",
  "revokeCert": "https://acme1.certdog.com/certdog/acme/alias1/revoke-cert",
  "meta": {
    "website": "https://krestfield.com/certdog",
    "termsOfService": "https://krestfield.com/acme/tos.pdf"
  },
  "newNonce": "https://acme1.certdog.com/certdog/acme/alias1/new-nonce",
  "newAccount": "https://acme1.certdog.com/certdog/acme/alias1/new-acct",
  "newOrder": "https://acme1.certdog.com/certdog/acme/alias1/new-order"
}
```

### Editing a Service

To edit a service, click the service and choose **View/Edit**:

<img src="./images/acme_service_actions.png" alt="The ACME service actions" style="zoom:40%;" />

The information previously entered will be displayed and can be edited. Note that if *Auto Generate Credentials* option was previously set, the created *Team* and *User* IDs will now be displayed and can be viewed:

<img src="./images/acme_edit_service.png" alt="Editing an ACME Service" style="zoom:40%;" />

Click **Update** to save the new settings

### Disabling a Service

From the ACME menu, select the service and choose **View/Edit**

Uncheck the **Enabled** button

If a client makes a request when the service is disabled the initial request will be rejected with an HTTP Forbidden response, the error message detailing that the service has been disabled

### Deleting a Service

From the ACME menu, select the service and choose **Delete**

Click **Yes** to confirm

## Viewing and Revoking Accounts

To view the ACME accounts that have been created for the service, from the ACME menu, select the service and choose **Manage Accounts**:

<img src="./images/acme_service_actions.png" alt="The ACME service actions" style="zoom:40%;" />

All accounts will be displayed:

<img src="./images/acme_accounts.png" alt="The ACME accounts of a service" style="zoom:40%;" />

To revoke an account, select it and click **Revoke**

The IP Address indicates the client IP address. The contact details are provided by the user when running the client. If EAB is used, the contact details are extract from the user that the initial EAB key are associated with (see External Account Binding below)

## External Account Binding

Use this if you want to pre-authorise clients, assigning the authorisation to an existing certdog user. Note that as an EAB key is associated with a user, the user must be present in certdog. The account can be local, Active Directory or Entra ID based

When EAB is enabled, only clients with a valid Key and Key Identifier will be permitted to create an ACME account on the server. This setting is per service i.e. one ACME service endpoint may require EAB, whilst another may allow auto account creation with no pre-authorisation

### Creating an EAB

To enforce, from the ACME menu, select the service you wish to enforce EAB on, and choose **View/Edit**

Check the **External Account Binding Required** option and click **Update**

<img src="./images/acme_eab_required.png" alt="External Account Binding Required" style="zoom:40%;" />

Back on the ACME Services page, click on the same service and choose **Manage EABs**:

<img src="./images/acme_service_actions.png" alt="The ACME service actions" style="zoom:40%;" />

The keys created for the service are listed, with the user each key is for and its Key Identifier (KID). The Directory URL to give to users is shown at the top (click it to copy). Use the search box to find a key by user or KID:

<img src="./images/acme_eab_keys.png" alt="The EAB keys of an ACME service" style="zoom:40%;" />

To add a new EAB, click **Add Key**

<img src="./images/acme_eab_add.png" alt="Choose the user for a new EAB key" style="zoom:40%;" />

Search for and select the user this key is to be associated with and click **Add Key**. Only enabled users are listed, as a key cannot be created for a disabled user

<img src="./images/acme_eab_created.png" alt="The new EAB MAC Key and KID" style="zoom:40%;" />

The *Directory URL*, *KID* and *EAB MAC Key* are displayed. Click a value to copy it, or click **Download (CSV)** to save them all to a file, and securely transport them to the user. An example certbot command is also shown. Note: the EAB MAC Key can not be displayed again. If it is lost then the existing EAB must be deleted and a new one created

Tick **I have copied or downloaded the secret** and click **Close**. The dialog can only be closed once this is ticked

The client will need to supply the *EAB MAC Key* and *KID* to their ACME client. For example with certbot:

```
certbot register --server https://certdog.acme.com/certdog/acme/internaltls/directory --eab-kid <KID> --eab-hmac-key <EAB MAC Key>
```

The client will then supply these details when requesting an ACME account. Certdog will validate the credentials, also checking that the associated user exists in certdog and is enabled. The client will then be permitted to create an ACME account. Once this has been created it will be used to authenticate to the server from then on

### Certificates Requested On Behalf Of the EAB User

> This feature is available from certdog 2.0

An ACME account created with an EAB key stays tied to the certdog user the key was created for. When the account requests a certificate, the ACME service names that user in its request to certdog (the same way a [certdog RA](certdog_ra_mode.html#on-behalf-of) names its users). The user is recorded:

* In the certificate's details, as **Requested on behalf of**, e.g. *jsmith (jsmith@acme.com) at ACME service 'internaltls'*
* In the certificate's history, e.g. *Certificate created by user 'ACMEUser-InternalTLSACME-4821' on behalf of 'jsmith' (jsmith@acme.com) via 'ACME service 'internaltls''. A CSR was provided*
* In the logs

<img src="./images/acme_cert_on_behalf_of.png" alt="A certificate issued through ACME, requested on behalf of the EAB user" style="zoom:40%;" />

Revocations made by the ACME account are recorded on behalf of the same user. A revocation made with the certificate's own private key (instead of the account) does not name a user, as whoever holds that key may not be the user

The user is **only recorded, for the audit trail**. The certificate is still owned by the ACME service's account and team (the *Owner* and *Team* above), and it is that account and team that decide what is allowed. The EAB user is not given the certificate and needs no permissions on the issuer

For the user to be recorded, the ACME service's account must have a role with **Act On Behalf Of Others** switched on. The built-in *ACME Service* role has this, so a service created with **Auto Generate Credentials** works without any changes. If the service uses an existing team, give it the *ACME Service* role, or a role of your own with **Act On Behalf Of Others** switched on (see [Roles](roles.html#additional-permissions))

No user is recorded, and the certificate is still issued as before, when:

* The account was created without an EAB key (e.g. a service that does not require EAB)
* The EAB key, or the user it was created for, has since been deleted
* The ACME service's account does not have **Act On Behalf Of Others**. certdog refuses the request naming the user, so the ACME service sends it again without the user and writes a warning to its log:

```
certdog refused a request from ACME alias 'internaltls' on behalf of user 'jsmith'. The ACME service's certdog account needs a role that allows Act on behalf of users (such as the ACME Service role) for the user to be recorded. Sending the request again without the user
```

### Deleting an EAB

From the ACME Services page, click on the service and choose **Manage EABs**:

<img src="./images/acme_service_actions.png" alt="The ACME service actions" style="zoom:40%;" />

Click the key to delete. Its details are shown, with a **Delete** button:

<img src="./images/acme_eab_delete.png" alt="Deleting an EAB key" style="zoom:40%;" />

Click **Delete** and confirm. The key can then no longer be used to create new ACME accounts. ACME accounts already created with the key are not affected and can still be used (revoke them from **Manage Accounts** if needed), but their certificates will no longer record the user

## Letting a Department Manage Its Certificates

Certificates issued through an ACME service belong to the service's team and are owned by the service's user, so by default only administrators can see and revoke them. To let the people the service was set up for (e.g. a department) find and revoke these certificates themselves, in the console or with the REST API or PowerShell, without changing the global settings, see [Managing Certificates Issued Through EST, SCEP and ACME](managing_interface_certificates.html)

## Troubleshooting

When using ACME clients such as certbot and win-acme they require that the server end point (the certdog ACME server) is protected with TLS and this certificate is trusted by the client application

If this is not the case, the client will fail to negotiate with the ACME service. You may see errors relating to SSL or certificate validation failures, e.g. certbot may log an error such as:

```
OpenSSL.SSL.Error: [('SSL routines', 'tls_process_server_certificate', 'certificate verify failed')]
```

And:

```
HTTPSConnectionPool(host='certdog.xserver.local', port=443): Max retries exceeded with url: /certdog/acme/alias1/directory (Caused by SSLError(SSLError("bad handshake: Error([('SSL routines', 'tls_process_server_certificate', 'certificate verify failed')])")))
```

To configure the certdog server with a TLS certificate, follow the steps [here](https://krestfield.github.io/docs/certdog/configure_server_ssl.html#configuring-the-servers-tls-certificates)

To add the required trust to the ACME client is to ensure that the root certificate from the chain that issued the certdog server TLS certificate is included in the trusted store of the ACME client machine

As an example, trusted certificates can be added to certbot explicitly by obtaining the chain (all CA certificates up to the root) in PEM format and pasting into a text file, in this order:

```
-- ROOT CA CERTIFICATE --
-- ISSUING CA CERTIFICATE --
```

For example the file may then look something like:

```
-----BEGIN CERTIFICATE-----
MIIEFDCCAfygAwIBAgIQKHKRdNhdBzyYWUI9b0HuxjANBgkqhki
...
d/sXZ8iiSfxXHZPV1JI0wAitRZqq4k8TJAJFKzMnrEPEErgki==
-----END CERTIFICATE-----
-----BEGIN CERTIFICATE-----
MIIEFDCCAfygAwIBAH1GfygAwIBAgIQKHKRdNhdjZTIMb2ns+fjN
...
d/sXZ8iiSfxXHZPV1JI0wAitRZqq4AJFKzMnrEPEErgki/eTaA==
-----END CERTIFICATE-----
```

If this file is named ``server-trust.pem`` then the following environment variable can be set before certbot is run:

```
export REQUESTS_CA_BUNDLE=/home/certbot-app/server-trust.pem
```

This will add the required trust chain for certbot

But refer to the latest documentation for your ACME client
