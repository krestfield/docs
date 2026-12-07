---
layout: default
title: Installation Troubleshooting
parent: Troubleshooting
grand_parent: Certdog
keywords: ["installation error", "install fails", "setup problem", "upgrade fails", "check failed", "exit code"]
---

# Certdog Installation Troubleshooting

> From version: 1.18.0

From 1.18 the installers (``install.ps1`` on Windows, ``configure.sh`` on Linux) and the upgrade scripts
(``upgrade.ps1``, ``upgrade.sh``) check the machine before they change anything. Most problems show up as a failed
check, with what to do:

```
  [ FAIL ] Installation folder        C:\Program Files\certdog contains a space or '#', which the database service
                                      cannot use. Move the certdog folder (e.g. to C:\certdog)

1 check(s) failed. Nothing has been changed. Resolve the above and run this script again.
```

Fix what the message says, and run the script again. This page explains each check, and what to do when something
fails after the checks.

* [Where to look](#where-to-look)
* [Windows installation checks](#windows-installation-checks)
* [Linux installation checks](#linux)
* [When the installation fails part way](#when-the-installation-fails-part-way)
* [Certdog does not start, or does not answer](#certdog-does-not-start-or-does-not-answer)
* [Upgrading](#upgrading)

## Where to look

| | Windows | Linux |
|---|---|---|
| The installer's log | ``install\installlog.txt`` and ``install\installlog.out`` | ``install/install_log.txt`` |
| The upgrade's log | ``logs\upgrade-<time>.log`` | ``logs/upgrade-<time>.log`` |
| Certdog's logs | ``logs\`` | ``logs/``, and ``logs/start.log`` |
| The database's log | ``mongodb\mongod.log`` | ``/var/log/mongodb/mongod.log`` |
| Service errors | Event Viewer: **Windows Logs > Application** | ``journalctl -u mongod`` |

Passwords are never written to these logs. On Windows, ``bin\collect-log-files.ps1`` zips the logs up, to send to
support@krestfield.com.

### Exit codes

The installers and upgrade scripts exit with:

| Code | Meaning | What to do |
|---|---|---|
| 0 | Success | |
| 1 | Failed part way | Do what the message says (often: run ``reset-db``, then install again) |
| 2 | A check failed. Nothing was changed | Fix what the check says, and run it again |
| 3 | Installed, but Certdog did not answer within 3 minutes | See [Certdog does not answer](#certdog-does-not-start-or-does-not-answer) |
| 4 | The parameters were not valid, or the EULA was not accepted | See ``Get-Help .\install.ps1 -Full`` or ``./configure.sh --help`` |

## Windows installation checks

### Windows

PowerShell 5.1 or later is needed. It is part of Windows Server 2016 and later. On older systems, install the
Windows Management Framework 5.1.

### Privileges

Run PowerShell **as Administrator** (right-click, **Run as administrator**).

### .NET Framework

The Certdog service needs .NET Framework 4.8. Install it from Microsoft, restart if asked, and run ``.\install.ps1``
again.

### Visual C++ Redistributable

The database needs the Visual C++ 2015-2022 (x64) runtime. It is in the ``install`` folder:

```powershell
.\VC_redist.x64.exe /install /quiet /norestart
```

### Installation folder

| Message | What to do |
|---|---|
| *contains a space or '#'* | The database service cannot use such a path. Move the ``certdog`` folder, e.g. to ``C:\certdog``, and run the installer from there |
| *certdog has already been installed here* | To upgrade, unzip the new version elsewhere and run its ``install\upgrade.ps1`` (see [Upgrading](upgrading.html)). To install again from scratch, run ``.\reset-db.ps1``, which deletes **all** data |
| *the database folder ..\mongodb\dbfiles holds data from an earlier installation* | An earlier installation was not completed, or was removed without its data. Run ``.\reset-db.ps1`` (which deletes **all** data), then ``.\install.ps1`` |
| *certdog is already installed on this machine, in ...* | Only one Certdog can be installed on a machine. Uninstall the other first (see [Windows Uninstall](uninstalling.html)), or upgrade it |

### Installation files

Files are missing from the package, usually because the zip was not fully extracted, or antivirus software
removed some. Delete the folder, unblock the zip, and extract it again.

### Disk space

2 GB is needed on the installation's drive. Free some space, or install on another drive.

### Java and MongoDB

If the package does not include them, the installer downloads Java from ``github.com`` and MongoDB from
``fastdl.mongodb.org``. If the machine cannot reach them, the check fails, naming the file to download and the
folder to unzip it to. Either allow the machine to reach those addresses (or set the proxy for this PowerShell
session), use the offline package ``certdog-fat.zip``, which includes both, or download the files elsewhere and
copy them over: see
[Installing without internet access](installation.html#installing-without-internet-access).

### Address and ports

| Message | What to do |
|---|---|
| *port 443 is already in use on this machine (e.g. by IIS)* | Stop what uses the port, or choose another (``-listeningPort``, ``-estPort``, ``-httpPort``). To find what uses it: ``Get-Process -Id (Get-NetTCPConnection -LocalPort 443 -State Listen).OwningProcess`` |
| *each need their own port* | The UI and API, EST, and CRL and OCSP services need three different ports |
| The address is not valid | Choose one of the machine's addresses from the list, or ``0.0.0.0`` |

## Linux

### Privileges

| Message | What to do |
|---|---|
| ``[ WARN ] Privileges`` *running as root* | Certdog will run as root. It works, but a user of its own is recommended: see [A user for Certdog](linux_installation.html#2-a-user-for-certdog) |
| *sudo is not installed* | Install it (``apt-get install sudo`` or ``dnf install sudo``), or run as root |
| *sudo needs a password, and an unattended install cannot enter one* | Run ``sudo -v`` first, in the same session, or allow the user to use sudo without a password |
| *... cannot use sudo* | Add the user to the ``sudo`` group (Debian, Ubuntu) or ``wheel`` group (Red Hat), then log in again |

### Installation folder

| Message | What to do |
|---|---|
| *has a space in it* | Move the ``certdog`` folder to a path without spaces |
| *certdog has already been configured here* | To upgrade, unpack the new version elsewhere and run its ``install/upgrade.sh`` (see [Upgrading](upgrading.html#linux)). To configure again from scratch, run ``./reset-db.sh`` (which deletes **all** data) |

### Installation files and system tools

Missing installation files: extract ``certdog.tar.gz`` again. Missing system tools: install the tools listed (all
are standard packages, e.g. ``openssl``, ``procps``).

### MongoDB

| Message | What to do |
|---|---|
| *mongod and mongosh must be installed* | Install ``mongodb-org`` from MongoDB's repository: see [Install MongoDB](linux_installation.html#1-install-mongodb). The ``mongodb`` package of some distributions is old, and has no ``mongosh`` |
| *version 6 is installed. MongoDB 7 or later is needed* | Upgrade MongoDB to 8 |
| *... is already configured for certdog* | The database has been configured by an earlier installation. To configure it again, which deletes **all** of its data, run ``./reset-db.sh`` first |

### Java

| Message | What to do |
|---|---|
| *is not included, and ... cannot be reached to download it* | Allow the machine to reach ``github.com`` (or set ``https_proxy``), use the offline package ``certdog-fat.tar.gz``, which includes Java, or put a Java 25 runtime in ``certdog/java`` |
| *curl or wget is needed to download it* | Install one of them, use ``certdog-fat.tar.gz``, or put a Java 25 runtime in ``certdog/java`` |
| *it cannot be downloaded for this processor* | Put a Java 25 runtime for the processor in ``certdog/java``, or give ``--java-home`` |
| *... bin/java was not found* | The folder given with ``--java-home`` is not a Java installation |
| The download fails | Check the machine can reach ``github.com`` (and ``objects.githubusercontent.com``), or set ``https_proxy``. Or put Java in ``certdog/java`` yourself |

### Disk space

1 GB is needed for the installation, and 2 GB for the database (``/var/lib/mongodb``).

### Ports

| Message | What to do |
|---|---|
| *port ... is already in use* | Stop what uses it (``sudo ss -tulpn`` shows what), or choose another (``--port``, ``--est-port``, ``--http-port``) |
| *only root can listen on ports below 1024* | Use ports from 1024, and forward 443 and 80 to them: see [Ports](linux_installation.html#ports) |
| ``[ WARN ] Ports`` *ss and netstat are not installed* | Neither ``ss`` nor ``netstat`` is installed (common in containers). Install ``iproute2``, or carry on if you know the ports are free |

## When the installation fails part way

If a step fails after the checks, the installer names the step and says what to do. Usually:

* **The Java download failed**: check the network or proxy, then run the installer again. Nothing else had been
  changed
* **The database step failed**: the database may be partly configured. See its log (above), fix the cause, then run
  ``reset-db`` (``.\reset-db.ps1`` or ``./reset-db.sh``) and the installer again. ``reset-db`` deletes **all** data,
  so only use it on a new installation
* **The Certdog service did not install (Windows)**: check that .NET 4.8 is installed (Event Viewer shows a
  *.NET Runtime* error if not), then run ``.\install-certdog-service.ps1``

On Windows, if the database service did not start, the Visual C++ runtime is usually missing or a mismatched
version is installed: run ``.\VC_redist.x64.exe`` from the ``install`` folder, then ``.\reset-db.ps1`` and
``.\install.ps1``.

### The database step fails with MongoServerSelectionError

``installlog.out`` shows, for example, *createreplicaset.js failed: MongoServerSelectionError: Server selection
timed out after 2000 ms*, although the database service started. The database was running, but did not answer the
installer's first (TLS) connection in time.

On Windows machines without internet access this is usually Windows checking the database's certificate: it
tries to fetch root certificate updates and revocation lists, and waits for each attempt to time out. Installers
since this was found wait up to 2 minutes for the database to answer, and give each database command a minute to
connect. With an older installer:

* Check ``mongodb\log\mongod.log`` (in the installation folder) for errors, to rule out another cause
* Allow the machine to reach ``ctldl.windowsupdate.com``, or, where policy allows, turn on the group policy
  *Computer Configuration > Administrative Templates > System > Internet Communication Management > Internet
  Communication settings > Turn off Automatic Root Certificates Update*
* Then run ``.\reset-db.ps1`` and ``.\install.ps1`` again

## Certdog does not start, or does not answer

The installer waits up to 3 minutes for Certdog to answer. The first start can take longer on a slow machine: wait
a few minutes, then go to ``https://127.0.0.1/certdog`` (Windows) or ``https://127.0.0.1:1443/certdog`` (Linux)
anyway. If it answers, the installation has worked.

If it does not:

**Windows**

1. Open **Services** and check that **Krestfield Certdog Database** and **Krestfield Certdog Service** are running.
   Start them if not (the database first), and refresh (F5): Certdog can take a minute to start
2. In **Event Viewer**, under **Windows Logs > Application**, look for errors from *Krestfield Certdog Service* or
   *.NET Runtime*
3. Look in ``logs\`` for Certdog's errors, in ``bin\console.out`` and ``bin\console.err``, and in ``tomcat\logs\``
4. To start it by hand and see its output, open PowerShell as Administrator and run ``bin\start-db.ps1``, then
   ``bin\start-tomcat.ps1``

The service waits up to 3 minutes for Certdog to answer, and stops it if it has not (``bin\console.out`` then ends
with *the API did not answer within 180 seconds*). On a slow server, make it wait longer: put the number of seconds
(e.g. ``300``) in ``config\starttimeout.conf``, then start the service again. Anti-virus software scanning Tomcat's
files is a common cause of a slow start: see the anti-virus tip in [Windows Installation](installation.html#tips).

**Linux**

1. Check that the database is running: ``systemctl status mongod``. Start it with ``sudo systemctl start mongod``
2. Start Certdog: ``bin/start-certdog.sh``, and watch ``logs/start.log``
3. Look in ``logs/`` and ``tomcat/logs/`` for Certdog's errors

{: .note }
> Before 1.18, Certdog started with ``start-certdog.sh`` on Linux stopped when the terminal or SSH session that
> started it was closed. From 1.18 it keeps running. On earlier versions, start it with
> ``nohup bin/start-certdog.sh &``

### The browser cannot connect

* Use the port the installer showed: on Linux, 1443 unless you chose another or forward 443 (see
  [Ports](linux_installation.html#ports))
* Check the machine's firewall allows the ports
* If Certdog listens on ``127.0.0.1`` only, it cannot be reached from other machines: reinstall with another address,
  or change the address in ``tomcat/conf/server.xml`` and restart Certdog

### The browser warns that the connection is not private

This is expected: the installation's TLS certificate is temporary. See
[Configure Server SSL](configure_server_ssl.html).

## Upgrading

The upgrade scripts check first, and change nothing if a check fails.

| Check | Message | What to do |
|---|---|---|
| Installation | *This is the new version's package* | You ran the upgrade against the new package itself. Give the installation with ``-installDir`` / ``--install-dir`` |
| Installation | *is not a configured certdog installation* | The folder given is not an installation: check the path |
| New version | *has been configured* | The new package was installed, not just unzipped. Unzip it again, somewhere else |
| New version | *is older than the installed* | To go back to an earlier version, use ``-restore`` with its backup (see [Going back](upgrading.html#going-back-to-the-previous-version)) |
| New version | ``[ WARN ]`` *is already installed* | The same version: the upgrade checks the files and puts back any that are missing |
| Installed files | ``[ WARN ]`` *no manifest (installed before 1.18)* | Expected when upgrading from 1.17: every configuration file that differs from the new version's is kept, with a ``.new`` copy beside it |
| Registration (Windows) | *the certdog service runs the installation in ...* | Upgrade that installation instead, or uninstall it |
| certdog service (Windows) | *is not installed* | Run ``install\install-certdog-service.ps1`` in the installation first |
| Permissions (Linux) | *cannot change ...* | Run the upgrade as the user who owns the installation (the one Certdog runs as), or as root |
| Java | *must be replaced ... neither curl nor wget* / *cannot be reached* | Put a Java 25 runtime in the new package's ``java`` folder before upgrading |
| Backup | *... MB free* / *cannot write to* | Free some space, or choose another folder with ``-backupDir`` / ``--backup-dir`` |
| mongosh | ``[ WARN ]`` *not found* | New database indexes are created when Certdog starts instead. Nothing to do |

### If the upgrade fails

If a step fails before Certdog starts, the upgrade puts the installation back as it was, and starts it. The failed
installation is kept beside it as ``certdog.failed-<time>``, for you (or support) to look into. Its log is in
``logs/upgrade-<time>.log``.

If Certdog does not start after the upgrade, the upgraded installation is left in place. Look at Certdog's logs,
and either fix the cause and start Certdog, or go back to the backup with ``-restore`` / ``--restore`` (see
[Going back](upgrading.html#going-back-to-the-previous-version)).

### After the upgrade, something behaves differently

* Look at the ``.new`` files the upgrade listed: a configuration file your site changed was kept, so a change the
  new version makes to it (e.g. a new logger in ``log4j2.xml``) is in the ``.new`` copy only
* Look at the end of ``config/application.properties``: settings the new version added are there, with their
  explanation
* The ADCS Agent and Driver are not upgraded with Certdog: see
  [Upgrade the ADCS Agent or Driver](upgrading.html#upgrade-the-adcs-agent-or-driver)
