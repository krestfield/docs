---
layout: default
title: Post Installation
parent: Installation
nav_order: 50
grand_parent: Certdog
---

# Certdog Post Installation Configuration

Once certdog has been installed, there are a few key pieces of configuration that should be carried out.

## Set the system URL

Certdog needs to be told how it will be accessed externally so it can populate the correct URLs for items such as CRL Distribution Points, OCSP end points and email links  

If this is not done, certdog will default to 127.0.0.1 within these URLs  

To set the *System URL*, from the menu select **Settings > General** (under **Management**). Before version 2.0, select **Settings**, then **Settings** (or **Email Settings** before version 1.16)

<img src="./images/system_url_suggest.png" alt="The System URL setting" style="zoom:80%;" />

Enter the URL containing the **DNS FQDN** at which certdog will be accessed externally. For example, often the server will have a DNS entry such as ``certdog.org.com`` and users would then access certdog via: ``https://certdog.org.com/certdog``. In this case System URL would be set to ``https://certdog.org.com/certdog``

From version 2.0:

* Click **Suggest** to choose from a list of likely addresses, such as the one your browser is using and the server's fully-qualified name. Each is checked, so the one that reaches certdog is easy to spot
* Certdog checks whether the URL entered reaches this certdog from your browser, and shows **Reaches this certdog from your browser** when it does. Click **Check again** after a change, for example to DNS
* If the check fails, a warning says why it may have failed. This is only a warning: certdog never changes the System URL itself, and if a load balancer or rewrite rule is in front of certdog, the address may still be right

Click **Update** to save the setting

See [Settings](settings.html) for more on this setting

## Set the logon timer

Initially a user will be logged out after 900 seconds and will then have to re-authenticate. To alter this, select **Settings > General** from the menu (**Settings** then **Settings** before version 2.0). Update these values:

* API Key Total Lifetime
  * This is the total time a user can remain logged in for, assuming they do not exceed the API Key Inactive Timeout value below. E.g. if this were set to 3600 seconds, after 1 hour they would be logged out regardless of how often they interacted with the system

* API Key Inactive Timeout
  * This is the period of inactivity, after which a user will be logged out. E.g. if this were set to 300 the user will be logged out if they are inactive for 5 minutes

Click **Update** once the chosen values have been set

## Set the private key retention period

When a user creates a certificate using the DN Request option, certdog generates the CSR (Certificate Signing Request) and keys on behalf of the user  

By default certdog does not store these keys - in which case the user must download the issued certificate immediately as a PKCS#12

However, certdog can securely store the keys for any period, allowing the user to download the certificate and keys in  PKCS#12/PFX, JKS or PEM formats for a time after generation. After the prescribed time period, the keys will be deleted  

For example, you could give users an hour during which they may return to the system and download their issued keys/certificates

To set this key retention period, from **Settings > General** update the **Private Key Retention Period** to the required value:

<img src="./images/settings_private_key_retention.png" alt="The Private Key Retention Period setting" style="zoom:50%;" />

Click **Update** to save.

## Create some CAs

To start issuing certificates, certdog either needs to host its own CAs, or interface to an external CA  

To create internal CAs, follow this guide:

[Create a Local CA Issuer](https://krestfield.github.io/docs/certdog/create_local_certificate_issuer.html)

To interface to an external Microsoft CA, follow this guide:

[Create an ADCS Issuer](https://krestfield.github.io/docs/certdog/create_adcs_certificate_issuer.html)

This requires the [ADCS Agent](adcsagent.html) to be installed

And to interface to an external EJBCA CA, follow this one:

[Create an EJBCA Issuer](https://krestfield.github.io/docs/certdog/create_ejbca_issuer.html)

## Set the SSL certificate

The server should have a trusted SSL certificate installed, associated with the server DNS name, so that the site is trusted by users  

From version 2.0, use the **manage-certs** script to request and install a new certificate. Follow the steps here:

[Replacing the UI and API certificate](manage_certificates.html#replacing-the-ui-and-api-certificate)

For versions before 2.0, follow the manual steps in [Configuring the Server's TLS Certificates](configure_server_ssl.html)

## Set up email reminders

To configure email reminders, you need to configure the Email Server settings, then the email details and frequency. See below on how to do this:

[Configure Email Settings](https://krestfield.github.io/docs/certdog/email_settings.html)

## Update the Database SSL certificate

The database listens on an SSL connection (the demo version does not impose this). This is configured with a default certificate made when certdog was installed. This certificate should be one issued from your internal trusted CAs  

From version 2.0, the **manage-certs** script replaces this certificate too. See [Replacing the database certificate](manage_certificates.html#replacing-the-database-certificate). For earlier versions, follow the steps here:

[Update Database SSL Certificate](update_the_db_certificate.html)