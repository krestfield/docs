---
layout: default
title: Managing Certdog's Own Certificates
parent: Users & Security
nav_order: 30
grand_parent: Certdog
keywords: ["manage-certs", "TLS certificate", "SSL certificate", "tomcatssl.p12", "dbssl.pem", "truststore.p12", "dbssltrust.jks", "trust store", "PKIX path building failed", "rollback"]
---
# Managing Certdog's Own Certificates

> From version: 2.0.0

Certdog uses three sets of certificates itself:

| | File (in ``config/sslcerts``) | Used for |
|---|---|---|
| **The UI and API certificate** | ``tomcatssl.p12`` | The HTTPS certificate of the web UI and REST API (and the EST service, if enabled) |
| **The database certificate** | ``dbssl.pem`` and ``dbssl_root.pem`` | TLS between certdog and its MongoDB database |
| **The trust store** | ``truststore.p12`` | The CA certificates certdog trusts for every TLS connection it makes: its database, Active Directory/LDAPS, OAuth providers, webhooks, email, revocation monitoring and CAs |

The **manage-certs** script shows them, replaces them and changes what certdog trusts. Each change is checked first,
backed up, and checked again once certdog has restarted. If certdog does not come back with the change, it is rolled
back automatically. A change can also be rolled back later.

On Windows, the [health check](health_check.html) checks these certificates each time certdog starts and once a day,
and writes a warning to the event log when one expires within 30 days.

* TOC
{:toc}

## The certificates a new installation has

From version 2.0, each installation makes its own certificates when it is installed. They are issued by a CA
created for that installation, whose private key is then discarded:

* ``tomcatssl.p12``: the UI and API certificate, for the server's name and ``127.0.0.1``
* ``tls_root.cer``: the root CA certificate that issued it
* ``dbssl.pem`` and ``dbssl_root.pem``: the database certificate, and the CA that issued it
* ``truststore.p12``: the public CA roots of certdog's Java, plus the installation's own root

Browsers do not trust these certificates until they trust ``tls_root.cer``. For production you should replace the UI
and API certificate with one from your own CA (see [Replacing the UI and API certificate](#replacing-the-ui-and-api-certificate)).

Earlier versions shipped the same certificates with every installation, whose keys are public. If an installation
still uses them, ``manage-certs status`` and the upgrade both say so. Replace them as described below.

If the files are put in ``config/sslcerts`` before installing, they are kept and none are made.

## Running manage-certs

**Windows**: from a PowerShell running as administrator (it restarts the certdog services):

```powershell
cd C:\certdog\bin
.\manage-certs.ps1
```

**Linux**: as the user certdog runs as (the user who installed it), not as root. It uses ``sudo`` for the database's
certificate, which the ``mongodb`` user owns:

```bash
/opt/certdog/bin/manage-certs.sh
```

**Docker**: run it in the container with ``--no-restart``, then restart the container. It cannot restart certdog from
inside the container:

```bash
docker cp certdog.pfx certdog:/tmp/
docker exec -it certdog /var/lib/certdog/certdog/bin/manage-certs.sh tls replace --file /tmp/certdog.pfx --no-restart
docker restart certdog
```

Run with no command, it shows the certificates in use and a menu:

```
certdog certificates (C:\certdog)
---------------------------------

  UI and API
  Subject                  CN=certdog.example.com
  Names                    dns:certdog.example.com, dns:localhost, ip:127.0.0.1
  Issued by                CN=certdog installation root certdog 20261208-143921,O=certdog
  Valid                    until 2029-03-12 (824 days)
  Used by                  UI and API (port 443), EST (port 8443)
                           Made for this installation. Browsers trust it only if they trust its root (config/sslcerts/tls_root.cer)

  Database
  Subject                  CN=certdog database
  Names                    ip:127.0.0.1, dns:localhost
  Issued by                CN=certdog installation root certdog 20261208-143912,O=certdog
  Valid                    until 2036-12-05 (3649 days)
  Used by                  MongoDB, port 27017

  Trusted certificates  (config/sslcerts/truststore.p12)
  Public CA roots          120 from Java
  Added                    2
                           certdog-installation-root-certdog-20261208-143921: certdog installation root ..., expires 2046-12-03
                           example-ldaps-root-ca: Example LDAPS Root CA, expires 2035-01-07

  1. Replace the UI and API certificate
  2. Replace the database certificate
  3. Trusted certificates
  4. Show certificate details
  5. Roll back a change
```

Each step asks for what it needs. Everything in the menu can also be done with a command, for scripts and
automation. ``help`` lists the commands:

```powershell
.\manage-certs.ps1 help
```

| Command | What it does |
|---|---|
| ``status`` | The certificates in use |
| ``show tls``, ``show db``, ``show trust`` | The details of one of them |
| ``tls replace <source>`` | Replace the UI and API certificate |
| ``db replace <source>`` | Replace the database certificate |
| ``trust list`` | The certificates certdog trusts |
| ``trust add <file> [--alias <name>]`` | Trust a CA certificate (or each one in a ``.p7b`` or PEM file) |
| ``trust remove <alias>`` | Stop trusting one |
| ``trust import-system [--all]`` | Trust the root certificates this server trusts that Java does not |
| ``trust refresh`` | Take Java's public CA roots from this installation's Java again |
| ``backups`` | The changes that can be rolled back |
| ``rollback [<backup>]`` | Put back what a change replaced (the latest change if none is given) |

The examples below use the Windows script. On Linux, use ``./manage-certs.sh`` with the same commands and options.

## Replacing the UI and API certificate

A new certificate can come from one of four sources (the ``<source>`` of ``tls replace`` and ``db replace``):

| Menu choice | Option | The certificate |
|---|---|---|
| A new certificate from certdog | ``--certdog-request --issuer <name>`` | Requested from certdog, for a key made on this server. The key never leaves the server |
| A certificate already in certdog | ``--certdog-id <id>`` | A certificate certdog has already issued. certdog must hold its key, unless it was requested by manage-certs on this server (see [Requests that need approval](#requests-that-need-approval)) |
| A file | ``--file <file>`` | A ``.p12`` or ``.pfx`` file, or PEM files with the key and certificates |
| A new certificate from this installation's CA | ``--generate`` | Made by a new CA created for this installation. Not trusted by browsers until its root, ``config/sslcerts/tls_root.cer``, is |

### From certdog

certdog can issue its own certificate. Choose **Replace the UI and API certificate**, then
**A new certificate from certdog**, and enter:

* certdog's URL (the default is this installation), and a user name and password, or an API token
* The **Certificate Issuer** to use: one whose profile or template issues TLS server certificates
* The subject (the default is ``CN=<this server's name>``) and the subject alternative names (the default is the
  server's full and short names, ``localhost``, ``127.0.0.1`` and the server's IP address)
* The key type and size: RSA 2048 (the default), RSA 3072, RSA 4096, EC P-256 or EC P-384

Or, as a command:

```powershell
$env:CERTDOG_PASSWORD = "..."
.\manage-certs.ps1 tls replace --certdog-request --issuer "Certdog TLS Issuer" `
    --dn "CN=certdog.example.com" --san dns:certdog.example.com --san ip:10.0.0.5 `
    --key ec256 --username admin --password-env CERTDOG_PASSWORD --yes
```

| Option | |
|---|---|
| ``--issuer <name>`` | The Certificate Issuer's name |
| ``--dn <dn>`` | The subject. Default: ``CN=<this server's name>`` |
| ``--san dns:<name>`` or ``--san ip:<address>`` | A subject alternative name. Repeat for each one. Default: the server's names and addresses, as above |
| ``--team <name>`` | The team the certificate belongs to, if the user is in more than one |
| ``--key rsa2048``, ``rsa3072``, ``rsa4096``, ``ec256`` or ``ec384`` | The key made on this server. Default: ``rsa2048`` |
| ``--certdog-url <url>`` | certdog's URL. Default: this installation |
| ``--username <name>`` and ``--password-env <variable>`` | The user to log in as, and the environment variable holding their password |
| ``--token-env <variable>`` | Instead of a user name and password, the environment variable holding an API token |

Passwords and tokens are only read from environment variables, so they are never on the command line.

#### Requests that need approval

If the Certificate Issuer needs requests to be approved, manage-certs stops and says so:

```
The request is waiting for approval in certdog (request 6578a1...).
Its key is kept on this server. Once it is approved, replace the certificate again and choose
'A certificate already in certdog' (or give --certdog-id 6578a1...)
```

The key is kept in ``config/sslcerts/pending``. Once the request has been approved, run:

```powershell
.\manage-certs.ps1 tls replace --certdog-id 6578a1...
```

### From a file

From a PKCS#12 file:

```powershell
$env:PFX_PASSWORD = "..."
.\manage-certs.ps1 tls replace --file C:\certs\certdog.pfx --file-password-env PFX_PASSWORD
```

From PEM files, give each file with its own ``--file``: e.g. the key, the certificate and the CA chain:

```powershell
.\manage-certs.ps1 tls replace --file C:\certs\certdog.key --file C:\certs\certdog.crt --file C:\certs\chain.pem
```

### With this installation's CA

``--generate`` makes a new certificate for this server from a new CA created for the installation, as the installer
does. It is useful to replace the certificates earlier versions shipped, or for a test system:

```powershell
.\manage-certs.ps1 tls replace --generate
```

Give browsers and clients ``config/sslcerts/tls_root.cer`` to trust.

### What is checked

Before anything is changed, the new certificate is checked. A check that fails stops the change, and nothing is
changed. A warning is shown, and you are asked whether to continue:

| Check | Fails if | Warns if |
|---|---|---|
| **Key** | It does not match the certificate, or is an RSA key of fewer than 2048 bits or an EC key of fewer than 256 bits | |
| **Validity** | The certificate has expired, or is not yet valid | It expires within 30 days |
| **Usage** | Its extended key usage does not include server authentication, or its key usage has neither digital signature nor key encipherment | |
| **Certificate** | It is one of the certificates earlier versions of certdog shipped, whose key is public | |
| **Names** | (database) certdog connects to the database by a name the certificate does not have | It has no subject alternative names (browsers reject it), or none of them is this server's name |
| **Chain** | | The chain is incomplete: its root is not included |
| **Trusted** | (database) certdog would not trust it | |

The current certificate and the changed files are then backed up, the new certificate is put in place, and certdog
is restarted. Once it has started, manage-certs connects to it and checks it is serving the new certificate. If it is
not, the change is rolled back and certdog is restarted again.

Add ``--yes`` to answer yes to every question (for scripts), and ``--no-restart`` to make the change without
restarting certdog. With ``--no-restart`` the change takes effect when certdog is next started, and is not checked.

### server.xml

The new certificate is written to ``config/sslcerts/tomcatssl.p12``, with a new random password, and
``tomcat/conf/server.xml`` is updated to use it: every connector that used the previous certificate (e.g. the UI and
API, and EST). The previous ``tomcatssl.p12`` and ``server.xml`` are in the backup. If ``server.xml`` named another
file or password, they are replaced in the same way. There is no need to edit ``server.xml`` by hand.

### ADCS Agents and other clients

Clients that connect to certdog must trust the new certificate's root. For the ADCS Agent, see
[Configuring the Server's TLS Certificates](configure_server_ssl.html#adcs-agents).

## Replacing the database certificate

```powershell
.\manage-certs.ps1 db replace --generate
```

The sources and options are the same as for the UI and API certificate. In addition:

* The certificate must be issued for the name certdog connects to the database by (``spring.data.mongodb.uri`` in
  ``config/application.properties``, normally ``127.0.0.1``)
* certdog must trust its issuer. If it does not, add the issuer with ``trust add`` first
* The database is restarted as well as certdog. On Linux this uses ``sudo``

The certificate is written to where MongoDB reads it (``certificateKeyFile`` in MongoDB's configuration file), and
to ``config/sslcerts/dbssl.pem``.

This is for a single certdog server, with its database. For a database cluster or a database on another server, see
[Updating the Database SSL Certificate](update_the_db_certificate.html).

## The trust store

``config/sslcerts/truststore.p12`` holds the CA certificates certdog trusts. It is used for every TLS connection
certdog makes: to its database, Active Directory and LDAPS, OAuth/OIDC providers, webhooks, email (SMTP over TLS),
OCSP responders and CRLs, and CAs.

It is made from:

* **Java's public CA roots**: those of the Java certdog runs on (shown as ``Public CA roots`` in ``status``)
* **Certificates added to it**: kept in ``config/sslcerts/trusted``, one ``.pem`` file each

### Trusting a CA

If a connection fails with an error such as:

```
PKIX path building failed: sun.security.provider.certpath.SunCertPathBuilderException:
unable to find valid certification path to requested target
```

certdog does not trust the certificate of the server it is connecting to. Get the certificate of the root CA (and,
if the server does not send it, the intermediate CA) that issued the server's certificate, and add it:

```powershell
.\manage-certs.ps1 trust add C:\certs\ldaps-root.cer
```

A ``.cer``/``.crt`` (DER or PEM), a PEM file with several certificates, or a ``.p7b`` can be given: each certificate
in it is added. ``--alias <name>`` names it (the default is taken from its common name, e.g. ``example-ldaps-root-ca``). certdog is restarted to use
it.

To see the certificate a server sends, and who issued it, run this from the certdog server:

```bash
openssl s_client -connect ldap.example.com:636 -showcerts
```

### Trusting the roots this server trusts

If the server already trusts your organisation's root CAs (e.g. they are in the Windows **Trusted Root Certification
Authorities** store, deployed by group policy), certdog can trust them too:

```powershell
.\manage-certs.ps1 trust import-system
```

This lists the roots this server trusts that certdog does not, and asks about each one. ``--all`` adds them all.

### Removing a certificate

```powershell
.\manage-certs.ps1 trust list
.\manage-certs.ps1 trust remove example-ldaps-root-ca
```

Only certificates that were added can be removed, not Java's public CA roots. A CA that certdog's own UI and API or
database certificate is issued under is not removed (certdog would no longer trust itself): replace that
certificate first.

### When certdog's Java changes

An upgrade makes the trust store again with the new Java's public CA roots, keeping every certificate that was added
to it. If certdog's Java is changed in another way, ``status`` warns that the trust store has the roots of a
different Java. Take the new Java's roots with:

```powershell
.\manage-certs.ps1 trust refresh
```

or choose **Trusted certificates**, then **Take Java's public CA roots from this installation's Java again**.

### Changing the trust store with keytool

Use manage-certs rather than keytool. A certificate added to ``truststore.p12`` with keytool is kept: manage-certs
adds it to ``trusted`` the next time it changes the trust store. Its password is ``temp1234!``.

## Backups and rolling back

Before each change, manage-certs backs up what it replaces to ``config/sslcerts/backups``. To see them:

```
.\manage-certs.ps1 backups

Changes that can be rolled back (newest first)
----------------------------------------------
  20261208-143915-db       Replaced the database certificate certdog database with certdog-db.example.com (...)
  20261208-143906-tls      Replaced the UI and API certificate certdog with certdog.example.com (...)
```

To put back what the latest change replaced:

```powershell
.\manage-certs.ps1 rollback
```

or a given change:

```powershell
.\manage-certs.ps1 rollback 20261208-143906-tls
```

## Exit codes

For scripts, manage-certs exits with:

| Code | |
|---|---|
| ``0`` | Done |
| ``1`` | Failed. Any change was rolled back |
| ``2`` | A check failed. Nothing was changed |
| ``3`` | Changed, but certdog was not restarted or checked (``--no-restart``) |
| ``4`` | Not valid (e.g. an unknown command, or not run as administrator) |

## Upgrading from 1.17

Before version 2.0 the trust store was ``config/sslcerts/dbssltrust.jks``. The upgrade makes ``truststore.p12`` from
it, keeping any certificate that was added to it, and leaves ``dbssltrust.jks`` as it was, for going back to 1.17.
certdog no longer uses it. Delete it once you no longer need to go back.

An upgrade never changes or removes certdog's keys and certificates. If the installation still uses the certificates
that earlier versions shipped, the upgrade says so at the end. Replace them with manage-certs:

```powershell
.\manage-certs.ps1 tls replace --generate
.\manage-certs.ps1 db replace --generate
```

or with your own certificates, as described above.
