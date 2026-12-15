---
layout: default
title: Windows Installation
parent: Installation
nav_order: 20
grand_parent: Certdog
keywords: ["install", "setup", "Windows Server", "install.ps1", "unattended"]
---

# Certdog Windows Installation

> From version: 2.0.0. For earlier versions see [Installing versions before 2.0](#installing-versions-before-20)

The installer checks that the machine is ready before it changes anything, asks for the few details it needs, shows
a summary for you to confirm, and then installs Certdog in five or six numbered steps. If the prerequisites are in
place, the whole installation takes about 10 minutes.

To try Certdog out with a single command, see the [Quick Installation Guide](quick_installation_guide.html). For
Linux see [Linux Installation](linux_installation.html), and for Docker see [Get the Docker Image](get_the_docker_image.html).

## Before you start

### Operating system

* Windows Server 2019, 2022 or 2025
* Windows 11 [^1]

### Required

* **Local administrator rights.** Run the installer from an elevated PowerShell (*Run as administrator*)
* **.NET Framework 4.8** (used by the Certdog service). It is part of Windows Server 2022 and later
* **Visual C++ Redistributable 2015-2022 (x64)** (used by the database). If it is missing, the installer tells
  you; it is included in the package as ``install\VC_redist.x64.exe``
* **2 GB of free disk space** on the drive you install to, plus room for the database as it grows. See
  [Recommended Hardware](hardware_requirements.html) for the CPU, memory and disk to use for your number of certificates
* **Free ports** for the three services (you can choose others during the installation):

| Service | Default port |
|---|---|
| UI and API (HTTPS) | 443 |
| EST (HTTPS) | 8443 |
| CRLs and OCSP (HTTP) | 80 |

* **Internet access to download Java and the database**, unless your package already includes them (see
  [Installing without internet access](#installing-without-internet-access))

{: .note }
> Install on a machine that does not already run MongoDB, IIS on port 443, or another web server on the ports
> above. The installer checks the ports and tells you if one is taken. To use an existing MongoDB instance, contact
> support@krestfield.com

## 1. Download and unzip

Download the installer as described in [Download Locations](download-locations.html).

Before unzipping, right-click the zip file, choose **Properties** and tick **Unblock** (if shown). This avoids
a prompt for each script the installer runs.

Unzip it to the folder Certdog will be installed in, for example:

```powershell
Expand-Archive .\certdog.zip C:\
```

This gives ``C:\certdog``. You can use another location, but **its path must not contain a space or a
``#``**, which the database service cannot use. So ``D:\apps\certdog`` is fine, but
``C:\Program Files\Krestfield\certdog`` is not: the installer refuses it before changing anything.

The folder looks like this:

```powershell
PS C:\certdog> dir

    Directory: C:\certdog

Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----        04/12/2026     09:00                agents
d-----        04/12/2026     09:00                bin
d-----        04/12/2026     09:00                config
d-----        04/12/2026     09:00                install
d-----        04/12/2026     09:00                logs
d-----        04/12/2026     09:00                tomcat
-a----        04/12/2026     09:00              7 VERSION
```

If there is no ``install`` folder, the zip was not fully extracted: delete the folder and unzip it again.

## 2. Run the installer

Open PowerShell **as Administrator**, go to the ``install`` folder and run ``install.ps1``:

```powershell
cd C:\certdog\install
.\install.ps1
```

{: .tip }
> If you see *Do you want to run software from this untrusted publisher?*, type **A** (Always run). The scripts are
> signed with a publicly trusted certificate, but your security settings may still ask you to confirm the signer

### The licence agreement

The installer shows where to read the End User Licence Agreement (EULA) and asks you to accept it:

```
Krestfield Certdog 2.0.0  |  Installation

  End User Licence Agreement (EULA): https://krestfield.s3.eu-west-2.amazonaws.com/certdog/KrestfieldCertdogEULA.pdf
  By installing this software you accept the terms of this licence agreement.
  Do you accept the EULA and wish to continue? (y/n): y
```

### Checking this system

Next it checks that the machine is ready. **Nothing is changed until every check passes.** Each check shows
``[  OK  ]``, ``[ WARN ]`` (it continues) or ``[ FAIL ]``:

```
Checking this system
  [  OK  ] Windows                    Microsoft Windows Server 2022 Standard, PowerShell 5.1.20348.2849
  [  OK  ] Privileges                 administrator
  [  OK  ] .NET Framework             4.8 or later
  [  OK  ] Visual C++ Redistributable 2015-2022 (x64)
  [  OK  ] Installation folder        C:\certdog
  [  OK  ] Installation files         complete
  [  OK  ] Disk space                 41.6 GB free
  [  OK  ] Java                       will be downloaded from github.com
  [  OK  ] MongoDB                    will be downloaded from fastdl.mongodb.org
```

If a check fails, the installer says what to do, then stops with *Nothing has been changed. Resolve the above and
run this script again.* For example, without the Visual C++ runtime:

```
  [ FAIL ] Visual C++ Redistributable the 2015-2022 (x64) runtime is needed by the database. Run .\VC_redist.x64.exe
                                      (or .\VC_redist.x64.exe /install /quiet /norestart), then run .\install.ps1 again

1 check(s) failed. Nothing has been changed. Resolve the above and run this script again.
```

See [Installation Troubleshooting](install_troubleshooting.html) for each check.

### The installation details

The installer then asks for:

1. **The database administrator's password.** The account is ``certmanadmin``. It manages the database's users;
   you will not need it day to day, but **record it**: it is needed to manage the database in future (for example
   to recover lost accounts). It cannot contain ``@``, ``:``, ``"`` or ``\``
2. **The first Certdog administrator**: a username, an email address and a password. This is who logs in to the
   UI first; they can then create other users. Every Certdog user has an email address, to which Certdog sends
   notifications
3. **The address and ports to listen on.** Choose an address from the list, or *0.0.0.0* to listen on all of
   them. Press **Enter** to accept each default port
4. **AI assistant access (MCP)**: whether AI assistants such as Claude may answer questions about your
   certificates, each user with their own API token. See [Certdog AI (MCP)](certdog-ai-mcp.html). You can
   enable it later with ``.\configure-mcp.ps1 -enableMcp``
5. **The Certdog ADCS Agent**: only needed to issue from, or sync with, a Microsoft CA. It can be installed later,
   or on another server. See [ADCS Agent](adcsagent.html)

Passwords are asked for twice and are never shown or written to the log.

### Checking the ports, and the summary

The installer checks that the address exists and that the ports are free, then shows a summary:

```
Checking the address and ports
  [  OK  ] Address                    0.0.0.0
  [  OK  ] UI and API (HTTPS)         port 443
  [  OK  ] EST (HTTPS)                port 8443
  [  OK  ] CRLs and OCSP (HTTP)       port 80

Summary
  Installation folder          C:\certdog
  UI and API                   https://0.0.0.0:443/certdog
  EST                          https://0.0.0.0:8443/.well-known/est
  CRLs and OCSP                http://0.0.0.0:80
  First administrator          pkiadmin (pki@example.com)
  Database                     MongoDB, as the service CertdogDB (data in ..\mongodb\dbfiles)
  AI assistant access (MCP)    not enabled
  Certdog ADCS Agent           not installed

Continue with the installation? (y/n): y
```

Check the summary, and type **y** to install. Anything else stops here, with nothing changed.

### The installation

The installation runs in numbered steps:

| Step | What it does |
|---|---|
| 1. Java | Downloads Java (Eclipse Temurin 25) and checks its SHA-256 hash, unless the package includes it |
| 2. Database | Downloads MongoDB (unless included), installs it as the **Krestfield Certdog Database** service, with TLS, a replica set and access control, and creates its accounts and the first administrator |
| 3. Certdog configuration | Writes Tomcat's configuration (``server.xml``) for the address and ports you chose |
| 4. AI assistant access | Enables MCP, if you asked for it |
| 5. Certdog service | Installs and starts the **Krestfield Certdog Service** |
| 6. Certdog ADCS Agent | Installs the agent, if you asked for it (see [ADCS Agent](adcsagent.html) for trusting Certdog's TLS certificate) |

If a step fails, the installer names the step and says exactly what to do before running it again, for example
*Run .\reset-db.ps1, then run .\install.ps1 again*.

Finally it waits for Certdog to answer (it can take a minute or two the first time), and shows what to do next:

```
Checking certdog
  Waiting for certdog to start (this can take a minute or two)...
  [  OK  ] certdog                    answering at https://127.0.0.1/certdog/api

certdog is installed.

Next
  Log in at                    https://127.0.0.1/certdog
                               as pkiadmin
  Documentation                https://krestfield.github.io/docs/certdog

Keep these safe, then delete them from this machine
  Master secret                C:\certdog\install\MasterSecret.txt
                               Needed to start the certdog service after a change to its configuration, and protects data
  Database administrator       certmanadmin, with the password you entered
  These files are encrypted under this Windows account.
```

### Keep the secrets safe

* **The master secret** (``install\MasterSecret.txt``) protects the keys and credentials Certdog stores. You need it
  to reinstall the Certdog service, change the account it runs as, or start Certdog by hand. **Back it up
  somewhere secure, then delete it from the server.** If it is lost, every credential stored in Certdog must be
  configured again
* **The database administrator's password** (``certmanadmin``): the one you entered, or, for an unattended
  installation, the generated one in ``install\DbAdminPassword.txt``

Both files are encrypted under the Windows account that ran the installer, so other accounts cannot read them.

The other files holding secrets are protected too. ``config`` (the database password in ``application.properties``,
and the keys in ``config\sslcerts``) and ``tomcat\conf`` (the TLS keystore password in ``server.xml``) can be opened
by administrators and SYSTEM only, as can the two files above. If you change the account the Certdog service runs
as, give that account **Modify** on ``config`` and ``tomcat\conf`` (an upgrade does this for you). Work in these
folders from an elevated PowerShell: Explorer, run without elevation, offers to add your own account to them.

## 3. Log in

Open a browser at the address shown, e.g. ``https://127.0.0.1/certdog`` (or the server's name).

Your browser warns that the connection is not private: Certdog uses a temporary TLS certificate until you give it
one your organisation trusts (see [Replace the temporary TLS certificate](#4-replace-the-temporary-tls-certificate)
below). Click **Advanced**, then **Continue**.

![The Certdog sign-in page](./images/login_page.png)

Sign in as the first administrator. You see the **Certificates** page, empty for now. The version is shown at the
foot of every page.

If you installed with ``-unattended`` and did not give a password, sign in as ``admin`` with the password
``password``. You are asked to choose a new password straight away.

## 4. Replace the temporary TLS certificate

The installation's TLS certificate is temporary, and is not trusted by browsers or API clients. For testing only,
you can trust it on a machine by importing ``config\sslcerts\dbssl_root.cer`` into the *Local Machine*'s
**Trusted Root Certification Authorities** store.

For any other use, give Certdog its own certificate: see [Configure Server SSL](configure_server_ssl.html), and
[Update the Database Certificate](update_the_db_certificate.html) for the database's.

## 5. After the installation

See [Post Installation](post-Installation.html), in particular setting the **System URL**, which Certdog uses in
CRL and OCSP addresses and in the links in its emails.

## Installing unattended

Everything the installer asks can be given as a parameter. With ``-unattended`` it asks nothing, and anything not
given takes its default:

```powershell
.\install.ps1 -unattended -acceptEula -firstAdminEmail pki@example.com
```

| Parameter | Default with ``-unattended`` |
|---|---|
| ``-acceptEula`` | Required with ``-unattended`` |
| ``-dbAdminPassword`` | Generated, and saved (encrypted) to ``install\DbAdminPassword.txt`` |
| ``-firstAdminUsername`` | ``admin`` |
| ``-firstAdminEmail`` | ``certdog@example.com`` |
| ``-firstAdminPassword`` | ``password``, which must be changed at first login |
| ``-listeningIpAddress`` | ``0.0.0.0`` (all addresses) |
| ``-listeningPort`` | ``443`` |
| ``-estPort`` | ``8443`` |
| ``-httpPort`` | ``80`` |
| ``-enableMcp`` | Not enabled |
| ``-installAdcsAgent`` | Not installed |
| ``-trustTlsRootCertificate`` | With ``-installAdcsAgent``: add Certdog's temporary TLS root to this machine's trusted roots, so the agent can connect. Never done unless given |

For example, a complete installation with nothing left to its defaults:

```powershell
$admin = Get-Credential -Message "The first certdog administrator"
$db = Read-Host -AsSecureString "The database administrator's password"

.\install.ps1 -unattended -acceptEula `
    -dbAdminPassword ([Net.NetworkCredential]::new('', $db).Password) `
    -firstAdminUsername $admin.UserName `
    -firstAdminPassword $admin.GetNetworkCredential().Password `
    -firstAdminEmail pki@example.com `
    -listeningIpAddress 0.0.0.0 -listeningPort 443 `
    -installAdcsAgent
```

### Exit codes

For automation, ``install.ps1`` exits with:

| Code | Meaning |
|---|---|
| 0 | Certdog is installed and answering |
| 1 | The installation failed part way. The message says what to do before trying again |
| 2 | A check before installing failed. Nothing was changed |
| 3 | Certdog is installed but did not answer within 3 minutes of starting |
| 4 | The parameters were not valid, or the EULA was not accepted |

Run ``Get-Help .\install.ps1 -Full`` for every parameter.

## Installing without internet access

The installer downloads Java and MongoDB unless they are already in the package. To install on a machine without
internet access, use the offline package, ``certdog-fat.zip``, which includes both (ask support@krestfield.com if
you do not have it). Unzip and run it exactly as ``certdog.zip``: the checks show Java and MongoDB as *included*.

Or put them in the standard package yourself before running the installer:

* **Java**: download the Eclipse Temurin 25 JDK zip for Windows x64 from [Adoptium](https://adoptium.net) and
  unzip it to ``C:\certdog\java``, so that ``C:\certdog\java\bin\java.exe`` exists. (A ``java`` folder holding
  just the zip's ``jdk-...`` folder is also accepted: the installer moves it up)
* **MongoDB**: unzip the MongoDB 8 zip for Windows to ``C:\certdog\mongodb``, so that
  ``C:\certdog\mongodb\bin\mongod.exe`` exists

The Java and MongoDB checks then show that the included copy will be used. If a component is neither included nor
downloadable, the check fails, before any questions are asked or anything is changed, and names the address the
machine could not reach and the file to download instead.

On a machine without internet access, the database step can take longer: see
[The database step fails with MongoServerSelectionError](install_troubleshooting.html#the-database-step-fails-with-mongoserverselectionerror).

## Logs

Everything the installer shows is also written to ``install\installlog.txt``; the output of the commands it runs
(the database, the services) is in ``install\installlog.out``. Passwords are never logged. Include both files if
you contact support.

## The Windows services

| Service | What it is |
|---|---|
| **Krestfield Certdog Database** (``CertdogDB``) | The database (MongoDB) |
| **Krestfield Certdog Service** | Starts and stops Certdog (Tomcat) |
| **Krestfield Certdog ADCS Agent** | Only if installed: connects Certdog to Microsoft CAs. See [ADCS Agent](adcsagent.html) |

Certdog is also listed in **Apps and Features** (as *Krestfield Certdog*), from where it can be uninstalled. See
[Windows Uninstall](uninstalling.html).

## Tips

* **Test first.** Install on a test server with the same Windows version, ports and network rules before
  production
* **Keep the zip.** Keep the installer zip you installed from until the installation has been running for a while
* **Choose the address deliberately.** *0.0.0.0* (all addresses) is simplest. Choose ``127.0.0.1`` only to try
  Certdog out on the server itself: nothing else can reach it
* **Use an account that will stay.** The master secret and generated passwords are encrypted under the account that
  runs the installer: use one that will not be deleted
* **Starting again.** To start a failed or test installation again from scratch, run ``.\reset-db.ps1`` (which
  deletes **all** data), then ``.\install.ps1``
* **Anti-virus software.** Anti-virus software that scans files as they are read can double the time Certdog takes
  to start, as Tomcat reads thousands of files from its applications each time. If your organisation's policy
  allows it, exclude these folders of the installation from real-time scanning: ``tomcat\webapps``,
  ``tomcat\crlwebapps``, ``tomcat\estwebapps``, ``tomcat\work`` and ``tomcat\temp``. This is your decision: Certdog
  works either way

## Installing versions before 2.0

Versions before 2.0 run ``install.ps1`` in the same way, but without the checks, summary or exit codes above, and
always ask for a master password to start the service. See the documentation that came with that version, or
contact support@krestfield.com.

[^1]: To use a Microsoft CA from Windows 10 or 11, also install the RSAT (Remote Server Administration Tools)
