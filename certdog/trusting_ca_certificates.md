---
layout: default
title: Trusting CA Certificates
parent: Using Certdog
grand_parent: Certdog
---

# Trusting CA Certificates

A machine only trusts the certificates a CA issues once it trusts the CA's **root certificate**. This page explains how
to add a CA certificate to the trusted certificates of:

* [The computer you are using](#from-certdog-trust-on-my-computer), with a script downloaded from certdog
* [A single Windows computer](#windows-a-single-computer)
* [Every computer in a Windows domain](#windows-every-computer-in-a-domain)
* [A Mac](#macos)
* [A Linux machine](#linux)

Trusting a root CA is a security decision: every certificate it issues will then be trusted. Only trust CAs your
organisation runs or relies on.

## Getting the CA certificate

* **Certificate Issuers**: choose the issuer, then **Download PEM** (the CA's certificates, in one file) or click a
  certificate in its list to download it on its own (``.cer``)
* **A CA certificate held in certdog** (e.g. one that was imported): open its details, then **Download > Certificate (.cer)**

Both files are PEM (Base64) encoded, which every command below accepts.

The certificate to trust is the **root**: the CA certificate whose issuer is itself. Intermediate (issuing) CA
certificates are not usually trusted directly: servers send them with their own certificate, or clients fetch them
from the address in the certificate (AIA). On Windows they can be added to *Intermediate Certification Authorities*,
which is never a trust decision.

## From certdog: Trust on my computer

A **global administrator** can download a script that makes the computer they are using to reach certdog trust a CA:

* **Certificate Issuers**: choose the issuer, then **Trust on my computer**. This trusts the issuer's CA certificates
* **A CA certificate's details**: open the **...** (more actions) menu, then **Trust on my computer...**

<img src="./images/trust_on_my_computer_button.png" alt="Trust on my computer on the Certificate Issuers page" style="zoom:40%;" />

certdog never changes any computer's trusted certificates itself, including the server it runs on. It only provides the script, which you run yourself

<img src="./images/trust_on_my_computer_dialog.png" alt="The Trust on my computer dialog" style="zoom:80%;" />

In the dialog, choose your computer's system: **Windows**, **macOS** or **Linux**. certdog picks the one your browser runs on where it can tell, and you can choose another if the script is for a different computer. The dialog says how to run the script on that system. Click **Download script** and save it

* **Windows**: run it from a PowerShell started with **Run as administrator**:

  ```powershell
  powershell -ExecutionPolicy Bypass -File .\trust-MyRootCA.ps1
  ```

  It adds a root CA certificate to **Trusted Root Certification Authorities** and any other CA certificate to **Intermediate Certification Authorities**, in the **Local Machine** stores

* **macOS**: run it from Terminal. It trusts the root CA certificate in the **System** keychain, which Safari, Chrome, Edge and Firefox use. macOS may ask for an administrator's password:

  ```bash
  sudo sh trust-MyRootCA.sh
  ```

* **Linux**: run it as root. It works out which Linux family it is running on and uses that family's folder and command (see [Linux](#linux)). It adds the root of the issuer's chain only, as any certificate added there is trusted as a root:

  ```bash
  sudo sh trust-MyRootCA.sh
  ```

The macOS and Linux scripts stop if they are run on another system

This only changes the one computer the script is run on. To trust the CA across your domain, see [Every computer in a domain](#windows-every-computer-in-a-domain). Software that keeps its own trusted certificates (such as Firefox on Linux, or Java) also needs the CA adding: see [Software with its own trusted certificates](#software-with-its-own-trusted-certificates)

This option is for global administrators only, and cannot be given to other users through a role. The scripts are downloaded with ``GET /admin/trustscript/issuer/{id}?os=`` and ``GET /admin/trustscript/cert/{id}?os=``, where ``os`` is ``WINDOWS``, ``MACOS`` or ``LINUX``

> To trust a CA on the certdog server itself, follow the steps below on that server. For the certificates certdog itself trusts for its own outgoing connections, use ``manage-certs trust add`` for the certificates certdog itself trusts (see [Managing Certdog's Own Certificates](manage_certificates.html#trusting-a-ca))

## macOS

Run this from Terminal (it asks for an administrator's password):

```bash
sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain rootca.cer
```

Or with the console: open **Keychain Access**, drag the certificate into the **System** keychain, double click it, expand **Trust** and set **When using this certificate** to **Always Trust**

## Windows: a single computer

Run one of these from an elevated command prompt or PowerShell (**Run as administrator**).

With ``certutil``:

```
certutil -addstore -f Root rootca.cer
```

For an intermediate (issuing) CA certificate, use the ``CA`` store:

```
certutil -addstore -f CA issuingca.cer
```

Or with PowerShell:

```powershell
Import-Certificate -FilePath .\rootca.cer -CertStoreLocation Cert:\LocalMachine\Root
Import-Certificate -FilePath .\issuingca.cer -CertStoreLocation Cert:\LocalMachine\CA
```

Or with the console: run ``certlm.msc``, right-click **Trusted Root Certification Authorities > Certificates**,
choose **All Tasks > Import...** and follow the wizard.

Always use the **Local Machine** stores (``certlm.msc``, ``Cert:\LocalMachine``). Adding a root to the *Current User*
store only affects that user, and Windows asks them to confirm it.

To remove it again (the thumbprint is shown in certdog's certificate details):

```
certutil -delstore Root <thumbprint>
```

## Windows: every computer in a domain

certdog never does this itself. There are two common ways.

### Publish it to Active Directory

A member of **Enterprise Admins** (or *Domain Admins* of the forest root domain) runs:

```
certutil -dspublish -f rootca.cer RootCA
```

and for an intermediate CA certificate:

```
certutil -dspublish -f issuingca.cer SubCA
```

Every computer in the forest adds it to its *Trusted Root Certification Authorities* (or *Intermediate
Certification Authorities*) store at its next Group Policy refresh. To pick it up straight away on a computer, run
``gpupdate /force`` or ``certutil -pulse``. See [Publishing CA Certs to Active Directory](../pki/publish_certs_to_active_directory.html)
for an example.

### Distribute it with Group Policy

Use this to trust the CA on only some computers (e.g. one OU or site), or where you manage trust through Group Policy:

1. Run ``gpmc.msc`` (Group Policy Management) as a domain administrator
2. Create a GPO linked to the domain or to the OU holding the computers (or edit an existing one)
3. Edit it and go to **Computer Configuration > Policies > Windows Settings > Security Settings > Public Key Policies**
4. Right-click **Trusted Root Certification Authorities**, choose **Import...** and select ``rootca.cer``
5. For an intermediate CA certificate, import it under **Intermediate Certification Authorities** instead

Computers apply it at their next Group Policy refresh, or straight away with ``gpupdate /force``.

Computers that are not in a domain (or are managed by Intune or another tool) need it added with that tool, or one
at a time as in [A single computer](#windows-a-single-computer).

## Linux

Each Linux family keeps the extra CA certificates it trusts in a folder, and has a command that rebuilds the system's
list from it. Run these as root (e.g. with ``sudo``). The file must be PEM (Base64) encoded.

| Family | Folder | Command |
|---|---|---|
| Debian, Ubuntu | ``/usr/local/share/ca-certificates/`` (the file must end ``.crt``) | ``update-ca-certificates`` |
| RHEL, CentOS, Rocky Linux, AlmaLinux, Oracle Linux, Fedora, Amazon Linux | ``/etc/pki/ca-trust/source/anchors/`` | ``update-ca-trust extract`` |
| SUSE Linux Enterprise, openSUSE | ``/etc/pki/trust/anchors/`` | ``update-ca-certificates`` |
| Alpine | ``/usr/local/share/ca-certificates/`` (the file must end ``.crt``) | ``update-ca-certificates`` |
| Arch Linux | (none needed) | ``trust anchor --store rootca.crt`` |

For example, on Ubuntu:

```bash
sudo cp rootca.cer /usr/local/share/ca-certificates/my-root-ca.crt
sudo update-ca-certificates
```

and on RHEL:

```bash
sudo cp rootca.cer /etc/pki/ca-trust/source/anchors/my-root-ca.crt
sudo update-ca-trust extract
```

If the command is missing, install the ``ca-certificates`` package first (e.g. ``apk add ca-certificates`` on Alpine).

To check that it is trusted, verify a certificate the CA issued against the system's list:

```bash
openssl verify server.pem
```

To remove it again, delete the file from the folder and run the command again (on Debian and Ubuntu,
``update-ca-certificates --fresh``).

## Software with its own trusted certificates

Some software ignores the operating system's list and keeps its own, so it needs the CA certificate as well. For
example:

* **Java**: ``keytool -importcert -cacerts -alias my-root-ca -file rootca.cer`` (as an administrator or root), or
  the trust store the application is configured with
* **Firefox**: on Windows, set ``security.enterprise_roots.enabled`` (or the *Certificates > ImportEnterpriseRoots*
  policy) so that it uses the Windows stores
* **Python** (requests, certifi): set ``REQUESTS_CA_BUNDLE`` to the system's list (e.g.
  ``/etc/ssl/certs/ca-certificates.crt``)
* **Node.js**: set ``NODE_EXTRA_CA_CERTS`` to the CA certificate's file
