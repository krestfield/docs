---
layout: default
title: Scripts
parent: API & Automation
grand_parent: Certdog
---

# Scripts

> This feature is available from Certdog 1.17

Certdog supports the running of scripts as part of [Workflows](workflows.html) and [Tasks](tasks.html)

Scripts can be used to carry out operations post certificate processing (request, issuance, revocation etc.), or act as approvers, making decisions on whether certificates may be issued or revoked. Or run regular tasks.

Some examples of usage include:

* Creating a ticket (in JIRA or ServiceNow etc.) when a certificate is nearing expiry

* Confirming that the SANs being requested are valid (e.g. registered in DNS) and approving or denying requests

* Push certificate data to another system or database

* Synchronising an AD CS database with the Certdog inventory (from version 2.0 this can also be done without a script, see [Synchronising Certificates from AD CS](adcs_certificate_sync.html))

* Generating weekly reports

Scripts can be Shell (Linux) or PowerShell (Windows/Linux) and must be uploaded prior to being specified in a Workflow

## Adding a Script

From the menu, select **Scripts** and then click **Add New Script**:

<img src="./images/image-20260826145820778.png" alt="image-20260826145820778" style="zoom: 67%;" />

The following information must then be entered:

* **Script Name**.  Enter a name for the script (this does not have to be the actual PowerShell or Shell script name

* **Description**. Enter a description (optional)

* **Script Type**. Choose either Shell or PowerShell. This determines what the script will be run with. In the [Settings](settings.html) menu, there are entries for *PowerShell Processor* and *Shell Processor* which are set to *powershell.exe* and *sh* by default, but these can be updated if required. From version 2.0 they can only be set to the interpreters allowed in application.properties (see [Script Security](#script-security))

* **Upload Script**. If the script resides on disk, click **Choose file** to navigate to this script, alternatively the script can be typed/pasted in to the *Script* section

  Note: Choosing a script in this way uploads the contents to the system. The file chosen will not be executed itself. If any changes to that file are made, it must be re-uploaded. This is to prevent uncontrolled external changes

* **Script**. Type or paste in the script data here. If *Upload Script* is chosen, the script contents will be displayed here. The script can be edited here now and when managing scripts later

Click **Add**

The script will now be available as an optional script in [Workflows](workflows.html) and [Tasks](tasks.html)

From version 2.0, adding a script is recorded as version 1 of its [history](#script-history), written to the logs, and the users who manage scripts are notified

### Logging

Output from scripts is written to the local text log (.e.g. c:/certdog/logs/ezsign.log). For example, the following PowerShell:

```powershell
Write-Host "-- Import from ADCS Starting --------------------"
Write-Host "   Importing 56 certificates from scca1.cromer.org\CA1..."
Write-Host "-------------------------------------------------"
```

Would result in the following log entries in the text logs:

```
2026-07-02 10:03:00.013 DEBUG certdogapi - [system] Running Task 'Import from ADCS'.
2026-07-02 10:03:00.037 DEBUG certdogapi - [system] Running script 'Import from ADCS'. Command: powershell.exe -File C:\certdog\scripts\57892009024066169511.ps1 -apiToken [APITOKEN] -apiUrl https://cd.cromer.org/certdog/api/
2026-07-02 10:03:00.287 DEBUG certdogapi - Script 'Import from ADCS' exited with code '0' output:
-- Import from ADCS Starting --------------------
   Importing 56 certificates from scca1.cromer.org\CA1...
------------------------------------------------
```

The log entries available via the UI (and API) contain fewer details (not the script output), to avoid clutter

From version 2.0, every run of a script is also logged at INFO level, so it can be found in [Search Logs](logs.html) at the default log level. Each run gives the script, its version and the SHA-256 hash of its content (to match the run to a version in its [history](#script-history)), what started it, and the user an API token was given for (if any). How the run ended is logged too: at INFO if the script exited with 0, otherwise at WARN (including when it timed out). E.g.

```
2026-12-17 10:03:00 Running script 'Import from ADCS' (ID 6762a0c1e4b0a1f2c3d4e5f6, version 3, content SHA-256 Q2xkZ2Z5ZW5qa2xtbm9wcXJzdHV2d3h5ejEyMzQ1Ng==) for scheduled task 'Import from ADCS'. An API token was given for user 'svc-import'
2026-12-17 10:03:00 Script 'Import from ADCS' (ID 6762a0c1e4b0a1f2c3d4e5f6) for scheduled task 'Import from ADCS' exited with code 0 after 0.3 seconds
```

The script's output is still only written to the text log, as it can be long and may hold information that should not be shown in the console. The API token given to the script is removed from the output before it is logged

Each change to a script (added, changed, restored or deleted) is logged at INFO level too, with who made it and the hash of the content before and after. E.g.

```
2026-12-17 09:41:12 Script 'Notify Owner' (ID 6762a0c1e4b0a1f2c3d4e5f7) was changed by user 'rpatel'. Now version 3. Changed: Content. Content SHA-256 was YWJjZGVmZ2hpamtsbW5vcHFyc3R1dnd4eXo=, now Q2xkZ2Z5ZW5qa2xtbm9wcXJzdHV2d3h5ejEyMzQ1Ng==
```

### Editing/Deleting Scripts

From the menu, select **Scripts**:

<img src="./images/image-20260515162648395.png" alt="image-20260515162648395" style="zoom:67%;" />

Clicking on a script will preview the script contents as well as provide the **View/Edit** and **Delete** options:

<img src="./images/image-20260515162750696.png" alt="image-20260515162750696" style="zoom:67%;" />

To delete, click **Delete**. To edit click **View/Edit**:

<img src="./images/image-20260826150021516.png" alt="image-20260826150021516" style="zoom:67%;" />

The script may be edited directly in the *Script* section or a new script uploaded.

When done, click **Update**

From version 2.0 the page shows the script's current version (e.g. *Version 3*), and **View History** opens its [history](#script-history). Each update that changes something is recorded as a new version, logged, and notified to the users who manage scripts. A deleted script's history is kept, and can be seen from **Deleted Scripts** on the Scripts page

## Script History

> This feature is available from Certdog 2.0

Scripts run code on the certdog server, so certdog keeps a record of every change to them. Each time a script is added, changed (its content, type, name or description), restored to an earlier version or deleted, a new version is kept in the script's history, with who made the change and when. Versions are never changed or removed, so the history stays after a script is deleted

Scripts that were added before version 2.0 are given a version 1, holding their content at the time of the upgrade, when certdog first starts. Their earlier history is not known

To see a script's history, select **Scripts** from the menu, click the script and choose **History**:

<img src="./images/scripts_list_history.png" alt="The History option of a script" style="zoom:40%;" />

The Scripts list also shows each script's current version and the start of the hash of its content

The versions are listed, newest first. Each shows what happened (*Added*, *Changed*, *Restored*, *Deleted* or *Recorded* for a script that existed before version 2.0), what changed, who made the change and when, and the start of the hash of its content. The current version is marked *Current*. Click a version to see its details and options:

<img src="./images/scripts_history.png" alt="A script's history" style="zoom:40%;" />

* **View**. Shows the content of that version
* **Compare**. Shows what changed in the content since the version before it, line by line. Lines added are shown in green and lines removed in red:

  <img src="./images/scripts_history_compare.png" alt="Comparing two versions of a script" style="zoom:40%;" />

* **Restore**. Sets the content (and type) of the script back to that of this version. The script's name and description are not changed. This is a change like any other: it is recorded as a new version (*Restored*, saying which version was restored), logged, and the users who manage scripts are notified:

  <img src="./images/scripts_history_restore.png" alt="Restoring a version of a script" style="zoom:40%;" />

  *Restore* is not offered for the version the script already has, or for a deleted script

### Deleted Scripts

When a script is deleted, its history is kept, including the content it had when it was deleted. To see deleted scripts, click **Deleted Scripts** on the Scripts page. Click a script to see its history:

<img src="./images/scripts_deleted.png" alt="Deleted scripts" style="zoom:40%;" />

A deleted script cannot be restored to a version. To use it again, view a version and add its content as a new script

### Notifications

Each change to a script (and to the script settings, see [Script Security](#script-security)) is sent as a notification (the bell at the top of the console) to the users who can manage scripts: Global Admins, and any user whose roles allow adding, changing, deleting or restoring scripts. The user who made the change is told too, so if their account was misused they see it. Changes to a script's content are shown as warnings; changes to only its name or description as information. Clicking the notification opens the script's history

### Who Can See the History

Seeing a script's history needs ``GET /admin/script/{id}/versions`` (and ``GET /admin/script/{id}/versions/{version}``), restoring a version needs ``POST /admin/script/{id}/versions/{version}/restore``, and listing the deleted scripts needs ``GET /admin/script/deleted``. Global Admins and the *Automation Manager* common role have these. A role of your own that was created from *Automation Manager* before version 2.0 does not have them until they are added (see [Roles](roles.html))

## Script Security

> This feature is available from Certdog 2.0

The *PowerShell Processor*, *Shell Processor* and *Script Path* [settings](settings.html) decide which program runs scripts, and where certdog writes script files. As a user who can change the Settings could otherwise set these to any program or folder, from version 2.0 they can only be set to what is allowed in ``application.properties``, which only someone with access to the certdog server can change:

```
# The interpreters allowed for PowerShell scripts, and for Shell scripts (comma separated)
scripts.allowed.processors.powershell=powershell.exe,powershell,pwsh,pwsh.exe,C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe,C:\\Program Files\\PowerShell\\7\\pwsh.exe,/usr/bin/pwsh,/usr/local/bin/pwsh,/opt/microsoft/powershell/7/pwsh
scripts.allowed.processors.shell=sh,bash,/bin/sh,/bin/bash,/usr/bin/sh,/usr/bin/bash

# Other folders scripts may be written to (comma separated). certdog's own scripts folder is always allowed
scripts.allowed.paths=
```

These, and the settings below, can only be changed in ``application.properties``. When these are not set, the defaults shown above are used: the usual PowerShell and shell interpreters, by name and in their standard locations, and only certdog's own *scripts* folder (which holds the default *scripts/work*). A folder inside an allowed folder is allowed too. A relative folder is relative to the certdog folder. In ``application.properties``, a backslash must be written as two (``C:\\tools``). Restart certdog after changing them

* On the Settings page, the processors are chosen from a list of the allowed interpreters, and the folders that scripts may be written to are shown under *Script Path*. A value that is not allowed is refused when the settings are saved
* The limits are also checked every time a script is written or run. A processor or folder that is not allowed (e.g. one set before upgrading to version 2.0) is never used: the script does not run, and an error is logged saying how to fix it. certdog also logs a warning when it starts if the saved settings are not allowed
* If a processor set before the upgrade is not allowed, it is shown on the Settings page marked *(not allowed)*. Choose an allowed one, or add it to ``application.properties`` and restart certdog:

<img src="./images/settings_script_processors.png" alt="A PowerShell processor that is not allowed" style="zoom:40%;" />

A change to the processors or the script path is logged, and sent as a notification to the users who manage scripts

### Turning Scripts Off

If scripts are not used, they can be turned off completely in ``application.properties``:

```
scripts.enabled=false
```

Restart certdog after changing it. While scripts are off:

* No script runs, from a workflow or a scheduled task. Each script that would have run is logged as not run
* A workflow that uses a script as an approval (*Use as Approval*) **rejects** the requests it matches, as the script cannot approve them
* Scripts cannot be added, changed or restored to a version. They can still be viewed and deleted, and their history seen
* The Scripts pages say that scripts are turned off, and **Add New Script** is disabled:

<img src="./images/scripts_disabled.png" alt="Scripts turned off" style="zoom:40%;" />

The default is ``true`` (scripts on). New installations, and upgrades to version 2.0, add ``scripts.enabled=true`` to ``application.properties`` so it is easy to find

### Signed Scripts

Scripts can be required to be signed, so that only scripts signed by someone you trust run, whoever uploads them:

```
scripts.signing.required=true
scripts.signing.trustedcerts=config/script-signers.pem
scripts.signing.trustedtimestampcerts=config/script-timestamp-signers.pem
```

* ``scripts.signing.trustedcerts`` is the **trusted signers** file: the certificates scripts may be signed with, or the CAs that issue them, in PEM format. ``config/script-signers.pem`` is used if it is not set
* ``scripts.signing.trustedtimestampcerts`` is the **trusted timestamping services** file: the timestamping services (or their CAs) whose timestamps are trusted, in PEM format. It is optional. ``config/script-timestamp-signers.pem`` is used if it is not set (see [Timestamps](#timestamps))

From version 2.0, the [manage-settings](manage_settings.html#trusted-script-signers) script makes these files from your certificate files, and changes these settings.

A relative path is relative to the certdog folder. Restart certdog after changing ``scripts.signing.required``; changes to the two files are picked up without a restart. The default for ``scripts.signing.required`` is ``false``. New installations, and upgrades to version 2.0, add ``scripts.signing.required=false`` to ``application.properties``, and list the two files commented out

Two kinds of signature are accepted:

* **Signed PowerShell scripts** (Authenticode), as made by ``Set-AuthenticodeSignature``, ``signtool`` or ``osslsigncode``. The signature is part of the script, in the ``# SIG # Begin signature block`` ... ``# SIG # End signature block`` comment block at its end. Upload the signed script as it is: no separate signature is needed
* **A separate signature** (a detached CMS/PKCS#7 signature of the script file), for Shell scripts, which have no standard way of carrying a signature, or for scripts signed with OpenSSL

#### Which certificate to sign with

The signing certificate must be trusted **by certdog**, through the trusted signers file, not by the Windows or Linux certificate store of the server. This is because:

* certdog checks the signature itself, before a script is saved and every time it runs, for PowerShell and Shell scripts alike, on Windows and Linux. The operating system's trust (e.g. PowerShell's execution policy) does not cover Shell scripts or Linux, and would trust every certificate the server trusts for any purpose
* The files are on the server, so only someone with access to the server can change who may sign scripts. They are not kept in the database or set in the console, so a certdog administrator (or someone who can change the database) cannot add a signer of their own

The signing certificate must:

* Be one of the certificates in the trusted signers file, or be issued (directly, or through intermediate CAs) by one of them. Intermediate CA certificates can be in the file, or included in the signature (Windows includes them)
* Have the *Code Signing* extended key usage (and, if it has a key usage extension, *Digital Signature*)
* Be valid when the script was signed, by a [trusted timestamp](#timestamps), or otherwise when the script is uploaded. After that, the script keeps running when the certificate expires, but stops running if the certificate, or its CA, is removed from the trusted signers file

What to put in the trusted signers file depends on where the signing certificate comes from:

* **From your own CA** (e.g. a certdog issuer, or a dedicated *Script Signing* CA): put the CA's certificate in the file. Every code signing certificate that CA issues can then sign scripts
* **From a public CA** (e.g. a code signing certificate bought from a commercial CA): put **only your own signing certificate** in the file, not the CA. Otherwise anyone who buys a code signing certificate from that CA could sign scripts that certdog would run. Put the CA's root in the trusted timestamping services file instead, so its timestamps are trusted (see below)

Revocation of the signing certificate is not checked. To stop the scripts signed by a certificate running, remove it (or its CA) from the trusted signers file

#### Signing a PowerShell script

Sign the script as usual on Windows, e.g. with a code signing certificate in the Windows certificate store (it can be on a smart card), and with a timestamp:

```powershell
$cert = Get-ChildItem Cert:\CurrentUser\My -CodeSigningCert | Select-Object -First 1
Set-AuthenticodeSignature -FilePath C:\scripts\notify.ps1 -Certificate $cert -TimestampServer http://time.certum.pl -HashAlgorithm SHA256
```

Use your CA's timestamping service for ``-TimestampServer``. Choose the certificate with ``Get-ChildItem Cert:\CurrentUser\My\<thumbprint>`` if there is more than one. ``signtool sign /fd SHA256 /tr <timestamp URL> /td SHA256 notify.ps1`` makes the same kind of signature, and so does ``osslsigncode`` on Linux

Then upload the signed ``.ps1`` file. certdog checks the signature as Windows does (the signature is of the script's text, up to its signature block), so the script must not be changed after it is signed. A change of line endings (Windows/Unix) or of the byte order mark does not matter

#### Signing with a separate signature

For Shell scripts (and any script signed with OpenSSL), make a **detached CMS (PKCS#7) signature** of the script file, in PEM (or Base64). Sign the file exactly as it will be uploaded; as for PowerShell scripts, line endings and a byte order mark do not matter. With OpenSSL:

```
openssl cms -sign -binary -in sync.sh -signer signer.pem -inkey signer.key -outform PEM -out sync.sh.p7s
```

A separate signature can also be made on Windows with .NET's ``SignedCms``:

```powershell
# Signs a script for certdog: a detached CMS (PKCS#7) signature of the file, saved as sync.sh.p7s
Add-Type -AssemblyName System.Security
$file = "C:\scripts\sync.sh"
$cert = Get-ChildItem Cert:\CurrentUser\My -CodeSigningCert | Select-Object -First 1
$content = New-Object System.Security.Cryptography.Pkcs.ContentInfo (,[System.IO.File]::ReadAllBytes($file))
$cms = New-Object System.Security.Cryptography.Pkcs.SignedCms $content, $true
$signer = New-Object System.Security.Cryptography.Pkcs.CmsSigner $cert
$signer.IncludeOption = [System.Security.Cryptography.X509Certificates.X509IncludeOption]::EndCertOnly
$null = $signer.SignedAttributes.Add((New-Object System.Security.Cryptography.Pkcs.Pkcs9SigningTime))
$cms.ComputeSignature($signer)
$pem = "-----BEGIN CMS-----`n" + [Convert]::ToBase64String($cms.Encode(), 'InsertLineBreaks') + "`n-----END CMS-----"
Set-Content -Path "$file.p7s" -Value $pem
```

Use ``X509IncludeOption.WholeChain`` instead of ``EndCertOnly`` to include the intermediate CA certificates in the signature

#### Timestamps

A signature made with a timestamp (as ``Set-AuthenticodeSignature -TimestampServer`` or ``signtool /tr`` add) records, from a timestamping service, when it was made. certdog uses that time to check the signing certificate was valid, so a script signed while its certificate was valid is still accepted when uploaded after the certificate has expired, as on Windows. This matters for certificates from public CAs, which are usually only valid for a year or so

A timestamp is only used if it can be trusted: its signature must be valid and cover the script's signature, and the timestamping service's certificate must be for time stamping and chain to the **trusted timestamping services** file (or to the trusted signers file). Put your timestamping service's root (or CA) certificate in ``config/script-timestamp-signers.pem``. A timestamp that cannot be trusted is ignored, and the signing certificate must then be valid when the script is uploaded

The timestamping services are kept in a file of their own so that a public CA's timestamping service can be trusted without trusting every code signing certificate that CA issues: a certificate in the timestamping services file is never used to check who signed a script

For example, for a script signed with a code signing certificate bought from a public CA, with that CA's timestamp:

* ``config/script-signers.pem``: your own code signing certificate only
* ``config/script-timestamp-signers.pem``: the public CA's root certificate (the one its timestamping service chains to)

#### Uploading a signed script

When adding or editing a script, choose the script file. A signed PowerShell script is recognised by its signature block, and needs nothing else. For any other script, also choose its signature with **Separate Signature**. The signature is checked when the script is saved: if it is not accepted the script is not saved (while signatures are required), and the reason is shown, e.g. the script was changed after it was signed, or the signer is not trusted. When it is accepted, who signed it, and its timestamp, are shown:

<img src="./images/scripts_signing_edit.png" alt="A signed PowerShell script" style="zoom:40%;" />

* **Changing a signed script** needs it signing again. For a signed PowerShell script, sign the changed script and upload it; for a separate signature, upload a signature of the new content with the change. A change that is not signed again is refused while signatures are required (when they are not, a separate signature is removed, and a PowerShell script is no longer shown as signed)
* **Renaming** a script, or changing its description, keeps its signature
* **Restoring** a version restores its signature too. An unsigned version cannot be restored while signatures are required
* While signatures are not required, a signed PowerShell script whose signature is not accepted is still saved, but not shown as signed. A separate signature is checked if there are trusted signers (and refused if it is not accepted); otherwise it is kept unchecked

The Scripts list shows which scripts are signed. While signatures are required it also shows which are not (they will not run), and says who scripts must be signed by:

<img src="./images/scripts_signing_list.png" alt="Signed and unsigned scripts" style="zoom:40%;" />

#### When scripts run

While ``scripts.signing.required=true``, the signature of a script is checked again every time it runs. A script does not run (and an error is logged saying why) if:

* It is not signed, e.g. it was added before signatures were required. Upload a signed version of it
* Its content no longer matches its signature (e.g. it was changed in the database)
* Its signer, or the signer's CA, is no longer in the trusted signers file
* The trusted signers file cannot be read. certdog also logs an error when it starts in this case, and a warning saying how many scripts are not signed

As when scripts are off, a workflow that uses a script that does not run as an approval rejects the requests it matches

certdog writes a signed PowerShell script to disk as it was uploaded, signature block included, so Windows' own checks (e.g. an *AllSigned* execution policy on the certdog server) still apply as well

#### Turning on signatures for existing scripts

1. Create the trusted signers file (e.g. ``config/script-signers.pem``, which [manage-settings](manage_settings.html#trusted-script-signers) makes from the ``.cer`` files you choose) with the certificates (or CA certificates) scripts will be signed with and, if your signatures are timestamped, the trusted timestamping services file
2. While ``scripts.signing.required`` is still ``false``, sign each script and upload it (for a separate signature, edit the script and choose its signature). The Scripts list shows each as *Signed* once its signature is accepted
3. Set ``scripts.signing.required=true`` and restart certdog. Any script that is not signed is shown as *Unsigned* and will not run

### The API Token Given to Scripts

When a workflow or task passes ``[APITOKEN]`` to a script, certdog creates an API token for the run and puts it in the script's arguments. The token only lasts as long as the script can run, is revoked as soon as the script ends, and is replaced by ``[APITOKEN]`` wherever certdog logs the command or the script's output. Because it is an argument, it can be seen in the server's process list while the script runs (and by process auditing that records command lines). Moving it elsewhere would mean changing every script that takes it as a parameter, so it is unchanged in this version

### Notes on Developing Scripts

Whether activated via a Workflow or Task, scripts will be run by the same account that is running the Certdog service. In Windows this will, by default be LOCAL SYSTEM (the account the Certdog Service is running under). On Linux this will be whatever account has been configured to run the service

Therefore, the scripts will only have the same permissions as those accounts

The scripts execute under the LOCAL SYSTEM account and therefore inherit its restricted environment. Because the SYSTEM PATH is limited, any calls to external utilities or components may require fully qualified paths. Failures arising from incomplete PATH resolution may appear as scripts running successfully for an interactive user but failing when executed within certdog

When uploading scripts be sure to examine contents and satisfy yourself that the script will be safe to run before committing. Especially if uploading one not developed by trusted parties. The purpose of scripts being uploaded in this way is intentional, to force a review and prevent scripts from being tampered with or swapped (e.g. if they were held on the file system)

When a script is specified in a Workflow or Task, several parameters may be passed. E.g.

* ``[APITOKEN]``
  * A temporary API authentication token that will enable the script to authenticate back to the Certdog API (directly or via the Certdog PowerShell module), enabling it to obtain additional information (or make updates, if permissions allow)
* ``[CERTDATAB64]``
  * The certificate data in Base64 format (without any header and footer)
* ``[CERTSUBJECT]``
  * The DN of the certificate

etc.

What parameters are available depend on if running as a Script or Workflow. See [Parameters](parameters.html) for the full list

For example, if our PowerShell script accepted the following parameters:

```powershell
param (
    [Parameter(Mandatory = $true]
    [string]$certId,
    [Parameter(Mandatory = $true]
    [string]$certSubject,
    [Parameter(Mandatory = $true]
    [string]$caller
)
```

These parameters could be passed in the correct order. e.g. ``[CERTID] [CERTSUBJECT] "Workflows"``

Alternatively parameter names can also be specified, in which case the order would not matter e.g. ``-certId [CERTID] -caller "Workflows" -certSubject [CERTSUBJECT]``

See [Workflows](workflows.html) for more information on configuring scripts to run as part of a workflow and [Scripts](scripts.html) for running regular tasks

You can also use the [Certdog PowerShell Module](powershell_module.html) within a script. The module is always written to the `scripts` folder before a PowerShell script is run, so you can import the module using a relative path.

```powershell
param(
    [Parameter(Mandatory = $true)]
    [string] $ApiToken
)

Import-Module .\certdog-module.psm1

Set-ApiToken -authToken $ApiToken
...
```

By default, the API URL is formed by adding `/api/` onto the system URL, and this is written to a configuration file picked up by the PowerShell module so does not need to be explicitly specified when using the PowerShell module. However, it is also available as a parameter (e.g. when calling the REST API directly) or can be provided explicitly

When using the PowerShell module you can override this URL as described in the [Certdog PowerShell Module](powershell_module.html) documentation. E.g.

```powershell
Set-ApiUrl -url "https://path/to/your/api/"
```
