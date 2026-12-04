---
layout: default
title: Quick Windows Installation
parent: Installation
nav_order: 10
grand_parent: Certdog
keywords: ["install", "quick start", "setup"]
---

# Certdog Quick Windows Installation

> From version: 1.18.0

This installs Certdog with one command, asking nothing. It is the quickest way to try Certdog out. For a
step-by-step installation, and for every option, see [Windows Installation](installation.html).

See [Download Locations](download-locations.html) to download Certdog, and unzip it to ``C:\``, giving
``C:\certdog``.

Open PowerShell **as Administrator**, and run:

```powershell
cd C:\certdog\install
.\install.ps1 -unattended -acceptEula
```

The installer checks the machine first (nothing is changed if a check fails), then installs Certdog with these
defaults:

| | |
|---|---|
| The first administrator | ``admin`` (``certdog@example.com``), with the password ``password``, which must be changed at first login |
| The database administrator | ``certmanadmin``, with a generated password saved (encrypted) to ``install\DbAdminPassword.txt`` |
| Listening on | All addresses, on ports 443 (UI and API), 8443 (EST) and 80 (CRLs and OCSP) |

When it has finished, go to [https://127.0.0.1/certdog](https://127.0.0.1/certdog) and log in as ``admin`` with the
password ``password``.

To choose your own administrator, and install the ADCS Agent (to use a Microsoft CA), give them as well:

```powershell
$admin = Get-Credential -Message "The first certdog administrator"

.\install.ps1 -unattended -acceptEula `
    -firstAdminUsername $admin.UserName `
    -firstAdminPassword $admin.GetNetworkCredential().Password `
    -firstAdminEmail pki@example.com `
    -installAdcsAgent
```

{: .note }
> Back up ``install\MasterSecret.txt`` and ``install\DbAdminPassword.txt`` somewhere secure, then delete them
> from the server. See [Keep the secrets safe](installation.html#keep-the-secrets-safe)

See [demo installation](demo_quickstart.html) for an installation that also sets up demonstration CAs and profiles.
