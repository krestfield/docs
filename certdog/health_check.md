---
layout: default
title: Health Check
parent: Administration
grand_parent: Certdog
keywords: ["health check", "Test-CertdogHealth", "check-health.sh", "event log", "Certdog Health", "1002", "scheduled task", "syslog", "journalctl", "certdog-health", "Linux", "certificate expiry", "disk space"]
---
# Health Check

> From version: 2.0.0 (Windows and Linux)

Certdog warns about the certificates it manages, but it cannot warn about the certificates it depends on itself.
If its UI/API certificate or its database certificate expires, or the disk fills with logs, certdog may not start,
and then it cannot tell anyone. The health check looks after these.

It checks:

| | What is checked |
|---|---|
| **The database certificate** | The key file (from ``mongod.cfg``) exists and holds a certificate and its key, it is in date, it chains to its CA, and it is valid for the host name certdog connects to |
| **The trust store** | ``config/sslcerts/truststore.p12`` opens and holds a certificate from the database certificate's chain, so that certdog trusts its database |
| **The UI and API certificate** | For each TLS connector in Tomcat's ``server.xml``: the key store opens with its password, holds a key, and its certificates are in date |
| **The running services** | The certificates the database and Tomcat are presenting, and whether they match the ones on disk (if not, a restart is needed to load the new one). Not checked at startup |
| **Logs and disk** | The size of the database, certdog and Tomcat logs, and the free disk space |

A certificate that expires within 30 days is a **warning**, and within 7 days (or already expired) is **critical**.
The result says how to replace it with [manage-certs](manage_certificates.html).

On Linux, the health check runs each time certdog starts. See [On Linux](#on-linux).

* TOC
{:toc}

## When it runs (Windows)

The health check runs by itself:

* **Each time the certdog service starts**, just before certdog is started. It only checks the files, as the
  services may not be listening yet. It never stops certdog from starting.
* **Every day at 06:00**, from the Scheduled Task **Krestfield \ Certdog Daily Health Check**, which runs as SYSTEM.
  This catches what happens between restarts, and also checks the running services.

The installer sets up the Scheduled Task, and an upgrade to 2.0 adds it. If it could not be set up, or to change its
time, run this from an elevated PowerShell in certdog's ``install`` folder:

```powershell
.\install-health-check.ps1 -at "07:30"
```

To stop the daily check, run ``.\install-health-check.ps1 -remove``. Uninstalling certdog removes it.

## The results: the Application event log

Each run writes one event to the Windows **Application** log, with the source **Certdog Health**:

| Event ID | Level | Meaning |
|---|---|---|
| 1000 | Information | Everything is OK |
| 1001 | Warning | Something needs attention soon, e.g. a certificate expires within 30 days |
| 1002 | Error | Something may stop certdog working, e.g. a certificate has expired or expires within 7 days |

The event says what started the check (the service starting, or the daily check) and lists each problem with the
file it is about. To be told about problems, point your monitoring tool at event ID **1002** (and **1001** if
wanted) from the source **Certdog Health**.

In Event Viewer: **Windows Logs** > **Application**, then **Filter Current Log** and choose the event source
**Certdog Health**.

## Running it yourself

The health check is ``bin\Test-CertdogHealth.ps1``. Run it from an elevated PowerShell, e.g. before an upgrade
or when certdog will not start:

```powershell
cd C:\certdog\bin
.\Test-CertdogHealth.ps1
```

Every check is listed with its result: OK, INFO, WARNING or CRITICAL. Some useful options:

| Option | |
|---|---|
| ``-ProblemsOnly`` | Show only the warnings and critical results |
| ``-SkipLiveCheck`` | Do not connect to the database and Tomcat (e.g. when they are stopped) |
| ``-WarningDays 60`` | Warn about certificates expiring within 60 days (default 30). ``-CriticalDays`` sets the other limit (default 7) |
| ``-EventLog`` | Also write the result to the event log |
| ``-JsonFile <file>`` | Also write every result to a JSON file |

The exit code is 0 if everything is OK, 1 if there are warnings and 2 if anything is critical.

``Get-Help .\Test-CertdogHealth.ps1 -Full`` describes every option.

## On Linux

### When it runs

The health check runs **each time certdog is started** with ``bin/start-certdog.sh``, just before certdog starts.
That includes at boot, if certdog is started by a systemd service as described in
[Linux Installation](linux_installation.html#starting-certdog-at-boot), and in a container. It checks the files: the database certificate, the trust store, the UI and
API certificate, the logs and the free disk space. It never stops certdog from starting.

A daily check is not set up on Linux yet.

### The results: the system log

Problems are shown when certdog is started, and written to ``logs/start.log`` and to the system log, with the tag
**certdog-health**:

| Priority | Meaning |
|---|---|
| info | Everything is OK |
| warning | Something needs attention soon, e.g. a certificate expires within 30 days |
| err | Something may stop certdog working, e.g. a certificate has expired or expires within 7 days |

The first entry of each run is a summary (e.g. ``certdog health check: CRITICAL (certdog startup (start-certdog.sh)) -
1 critical, 0 warning(s)``), followed by one entry for each problem, with the file it is about. To see them:

```bash
journalctl -t certdog-health
```

(or ``grep certdog-health /var/log/syslog`` where the system log is written to a file). To be told about problems,
point your monitoring tool at entries with the tag ``certdog-health`` and the priority ``err`` (and ``warning`` if
wanted).

MongoDB's copy of the database key (in ``/etc/mongodb-certdog``) can usually only be read by root. The check never
asks for a password, so it checks certdog's own copy, ``config/sslcerts/dbssl.pem``, instead (``manage-certs.sh``
keeps the two the same).

To start certdog without the check, set ``CERTDOG_SKIP_HEALTH_CHECK=1``.

### Running it yourself

Run ``bin/check-health.sh`` as the user certdog runs as, e.g. before an upgrade or when certdog will not start:

```bash
/opt/certdog/bin/check-health.sh
```

Every check is listed with its result: OK, INFO, WARNING or CRITICAL. Some useful options:

| Option | |
|---|---|
| ``--problems-only`` | Show only the warnings and critical results |
| ``--warning-days 60`` | Warn about certificates expiring within 60 days (default 30). ``--critical-days`` sets the other limit (default 7) |
| ``--syslog`` | Also write the result to the system log |

The exit code is 0 if everything is OK, 1 if there are warnings, 2 if anything is critical and 3 if the check could
not be run. ``check-health.sh --help`` describes every option.
