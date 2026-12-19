---
layout: default
title: Managing Settings
parent: Administration
grand_parent: Certdog
keywords: ["manage-settings", "manage-settings.ps1", "manage-settings.sh", "application.properties", "change settings", "restart certdog", "database password", "certmanuser password", "SetDatabasePassword", "trusted signers", "scripts.signing.trustedcerts", "cron", "rollback"]
---
# Managing Settings

> From version: 2.0.0 (Windows and Linux)

Most of certdog's settings are changed in the console, on the [Settings](settings.html) page. The others are in a
file on the server, ``config/application.properties``: when the expiry check runs, how scripts may run, how often
the OCSP responder looks for changes, the database certdog uses, and so on.

The **manage-settings** script shows, checks and changes the settings in that file, so you do not need to edit it
yourself. It:

* Checks each value before saving it, so a mistake cannot stop certdog starting
* Backs up the file, restarts certdog and checks that it came back
* Puts the old settings back by itself if certdog does not start with the new ones

It also [manages the certificates trusted to sign scripts](#trusted-script-signers) and
[changes certdog's database password](#changing-the-database-password).

* TOC
{:toc}

## Running manage-settings

**Windows**: from a PowerShell running as administrator (only administrators can read the settings file, and the
script restarts certdog):

```powershell
cd C:\certdog\bin
.\manage-settings.ps1
```

**Linux**: as the user certdog runs as (the user who installed it):

```bash
/opt/certdog/bin/manage-settings.sh
```

Use your own installation's folder if it is different. The rest of this page shows the Windows commands. On Linux
they are the same, with ``manage-settings.sh``.

Run with no command, it shows the settings that have been changed from their defaults, and a menu:

```
certdog settings (C:\certdog\config\application.properties)
-----------------------------------------------------------

  Database
    spring.data.mongodb.uri                        mongodb://certmanuser:********@127.0.0.1/certman?tls=true

  Every other setting is at its default

  (status --all, or "Show every setting", lists every setting with its default)

  What would you like to do?
     1  Change a setting
     2  Show every setting
     3  Check the settings
     4  Trusted script signers (none)
     5  Trusted timestamping services (none)
     6  Change the database password
     7  Restart certdog
     8  Roll back a change
```

Passwords are never shown.

## Changing a setting

1. Choose **Change a setting**, then the group it is in and the setting
2. Enter the new value. If it is not valid, the script says why and asks again
3. Change any other settings you want to. Nothing has been saved yet
4. Choose **Apply** (shown once there is a change to make). The script saves the changes, restarts certdog and checks it is running

Certdog is unavailable for a minute or two while it restarts.

To go back to a setting's default, press Enter without a value, or choose **Go back to the default** from its list.

The same can be done with one command. This changes two settings, with one restart:

```powershell
.\manage-settings.ps1 set revmon.threads=8 "certexpirycheck.cron=0 30 1 * * ?"
```

It shows what will change, and when a schedule will next run, before asking you to confirm:

```
Changes
-------
  revmon.threads               default (4)  ->  8
  certexpirycheck.cron         default (0 15 2 * * ?)  ->  0 30 1 * * ?
  Next runs                    Sun 20 Dec 2026 01:30:00
                               Mon 21 Dec 2026 01:30:00
                               Tue 22 Dec 2026 01:30:00
```

A value that is not valid is refused, and nothing is changed:

```
  revmon.threads               PROBLEM: must be a whole number from 1 to 256

Nothing was changed: correct the problems above first
```

### Schedules

Settings that end in ``.cron`` say when something runs, as six values: second, minute, hour, day of month, month and
day of week. For example:

| Value | Runs |
|---|---|
| ``0 15 2 * * ?`` | Every day at 2:15 AM |
| ``0 30 1 * * ?`` | Every day at 1:30 AM |
| ``0 0 6 * * MON-FRI`` | Monday to Friday at 6:00 AM |

Check the **Next runs** the script shows are what you meant.

### Finding out what a setting does

``get`` explains one setting, and ``status --all`` lists them all:

```powershell
.\manage-settings.ps1 get certexpirycheck.cron
.\manage-settings.ps1 status --all
```

```
certexpirycheck.cron
--------------------
  What it does                 When the expiry check runs, sending the reminders that are due
  Value                        0 15 2 * * ?
  Default                      0 15 2 * * ?
  Takes effect                 when certdog is restarted
```

## Checking the settings

**Check the settings** (or ``check``) checks every setting in the file and changes nothing. Use it if the file has
been edited by hand, or if certdog does not start:

```powershell
.\manage-settings.ps1 check
```

It also says if the file was changed after certdog started, in which case certdog is not using all of it yet.

## Trusted script signers

If your [scripts must be signed](scripts.html), certdog needs to know whose signatures to accept. You
choose the certificate files, and the script makes the files certdog needs from them.

1. Choose **Trusted script signers**, then **Add trusted certificates**
2. Enter the path of a certificate file (``.cer``, ``.crt``, ``.pem`` or ``.p7b``)
3. Enter another, or press Enter when you have added them all

Or with one command, which can be given several files:

```powershell
.\manage-settings.ps1 signers add C:\certs\codesigning.cer
```

The script shows each certificate before adding it, and warns you if it does not look suitable (for example, if it is
not for code signing, or has expired). Certdog uses the change at once: it does not need a restart.

Adding signers does not by itself make certdog insist on signatures. Once there is at least one, the same menu offers
**Require signed scripts**. Sign your existing scripts before you choose it, as unsigned ones will no longer run.

{: .note }
> Anyone who can sign with a certificate you add, or with one issued by a CA you add, can have their scripts run by
> certdog. For a certificate bought from a public CA, add only your own certificate and not the CA's

**Trusted timestamping services** works in the same way (the command is ``timestamp-signers``). Add the timestamping
service your signatures use, so that a script signed before its certificate expired still runs afterwards.

To see or remove the trusted certificates:

```powershell
.\manage-settings.ps1 signers list
.\manage-settings.ps1 signers remove 1
```

See [Scripts](scripts.html) for how signing works.

## Changing the database password

Certdog connects to its database as the user ``certmanuser``. **Change the database password** changes that password
in both places it is needed, the database and the settings file, then restarts certdog. If certdog cannot connect
with the new password, the old one is put back in both.

You need the password of the database administrator, ``certmanadmin``, which was set when certdog was installed.

```powershell
.\manage-settings.ps1 db-password
```

It asks for a new password. To have a strong one made for you instead:

```powershell
.\manage-settings.ps1 db-password --generate
```

{: .note }
> If several certdog servers share one database, they all use this password. After changing it on one server, update
> the password in ``spring.data.mongodb.uri`` on each of the others and restart them. They cannot open new database
> connections until you do. The legacy [ADCS Driver](adcsdriver.html) keeps its own copy as well, so its
> configuration script must be run again

## Undoing a change

Every change is backed up first, in ``config/backups/settings``. To undo one, choose **Roll back a change**, or:

```powershell
.\manage-settings.ps1 backups
.\manage-settings.ps1 rollback
```

``backups`` lists the changes, newest first. ``rollback`` undoes the latest, or the one you name:

```
Changes that can be rolled back (newest first)
----------------------------------------------
  20261219-200527-settings     Changed revmon.threads, certexpirycheck.cron
  20261219-200526-signers      Trusted 1 certificate(s) as trusted script signers
```

The backups can hold the database password, so only those who can read the settings file can read them.

## Using it from a script

Every command can be run without questions, by adding ``--yes``:

```powershell
.\manage-settings.ps1 set log.ocsprequests=false --yes
```

| Option | |
|---|---|
| ``--yes`` | Answer yes to every question |
| ``--no-restart`` | Save the change without restarting certdog. It is used when certdog is next started |
| ``--value-env <variable>`` | With ``set <setting>``, take the value from an environment variable. Use it for passwords, so that they are not in the command |

| Exit code | Meaning |
|---|---|
| 0 | Done |
| 1 | It failed, and was rolled back |
| 2 | A value is not valid. Nothing was changed |
| 3 | Changed, but certdog was not restarted or not checked (e.g. with ``--no-restart``) |
| 4 | The command is not valid |

``.\manage-settings.ps1 help`` lists every command.

## With several certdog servers

Each server has its own settings file, so make the change on each one. Some settings are meant to differ: for example,
``email.thisserver.send`` should be ``true`` on one server only.

On Kubernetes there is no settings file to manage. These settings are set in the Helm chart instead: see
[Customising with Helm](customising_with_helm.html).

## If something goes wrong

| What you see | What to do |
|---|---|
| **Administrator rights are required** | Open PowerShell with *Run as administrator*, and run the script again |
| **certdog has no setting ...** | The name is not one certdog uses. The script suggests the nearest one. ``status --all`` lists them all |
| **The database administrator could not log in** | The ``certmanadmin`` password is not right. Nothing was changed |
| The change was rolled back | Certdog did not start with the new settings. The old ones are back in use. See [Logs](logs.html) for the reason |
