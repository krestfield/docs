---
layout: default
title: PowerShell Module
parent: API & Automation
grand_parent: Certdog
keywords: ["cmdlets", "automation", "scripting"]
---

# PowerShell Module

This module allows management of the certdog application from the command line, or can be integrated with your own scripts 

### Running from the Command Line

The module works in Windows PowerShell 5.1 and in PowerShell 7, on Windows, Linux and macOS.

On Windows, open a PowerShell window and navigate to ``[certdog install]\bin`` e.g. ``c:\certdog\bin``. On Linux the module is in ``[certdog install]/bin/utils`` e.g. ``/opt/certdog/bin/utils``, and is run with PowerShell 7 (``pwsh``). The module can also be copied to and run from another computer.

Import the module:

```powershell
Import-Module .\certdog-module.psm1
```

From version 2.0 the module can also be imported with its manifest, ``certdog-module.psd1``, which is in the same folder.

To view the available commands run:

```powershell
Get-Command -Module certdog-module
```

From version 2.0 every command has help, with examples:

```powershell
Get-Help Request-Cert -Examples
Get-Help Search-Certs -Full
```

#### The certdog address

The module finds the certdog API address in this order: the address given with ``Set-ApiUrl``, the ``CERTDOG_URL`` environment variable, an ``apiurl.conf`` file (in the current folder, the module's folder or the certdog config folder), then (on Windows) the address saved in the registry when certdog was installed, and finally ``https://127.0.0.1/certdog/api``. For example:

```powershell
Set-ApiUrl https://certdog.example.com/certdog/api
```

If certdog's TLS certificate is not trusted (for example a test server with a self-signed certificate), run ``IgnoreSSLErrors`` first.

#### Logging in

Login with:

```powershell
login -username [username] -password [password]
```

Or just type ``login`` to be prompted. From version 2.0 you can give ``-credential`` instead. Give it a username and you are asked for the password, or give it a PSCredential:

```powershell
login -credential admin
login -credential (Get-Credential -Message "certdog login")
```

Use ``Get-Credential -Message`` rather than a bare ``Get-Credential``. In Windows PowerShell 5.1, a bare ``Get-Credential`` can show a ``Credential:`` prompt in the console that expects a username. If you press Enter there without typing one, the command fails.

Alternatively, provide an API token:

```powershell
Set-ApiToken -authToken [API Token]
```

See [here](https://krestfield.github.io/docs/certdog/users.html#api-tokens) for details on obtaining an API token

From version 2.0, ``Connect-Certdog`` sets the address and logs in with one command. Unlike ``login``, it stops a script if the login fails:

```powershell
Connect-Certdog -url https://certdog.example.com/certdog/api -credential admin
Connect-Certdog -url https://certdog.example.com/certdog/api -apiToken $token
```

If no one has logged in, the module uses the API token in the ``CERTDOG_API_TOKEN`` environment variable, if it is set. This suits scheduled scripts.

### Examples

<u>Show available Certificate Issuers</u>

```powershell
Get-Cas
```

or

```powershell
Get-Cas | Format-Table
```

<u>Show available CSR Generators</u>

```powershell
Get-CsrGenerators
```

<u>Request a certificate from a CSR (provided as a file)</u>

```powershell
Request-CertP10 -caName "Microsoft TLS" -csrFilename C:\Downloads\server22.certdog.local.csr
```

Where caName is the issuer name as configured within Certdog. This is the name that will be displayed when the ``cas`` command is run (above)

<u>Request a certificate from a CSR (provided as data within a variable)</u>

```powershell
# Read the CSR data
$csrData = Get-Content C:\Downloads\server22.certdog.local.csr
# Send to Certdog
Request-CertP10 -caName "Microsoft TLS" -csr $csrData
```

<u>Request a certificate with Certdog creating the CSR</u>

```powershell
$cert = Request-Cert -dn "CN=PowerShell Test,C=GB" -caName "Microsoft TLS" -csrGeneratorName "RSA 2048 Generator" -p12Password "password"
```

Then save as a PFX. ``p12Data`` is base64, so it is decoded first:

```powershell
[System.IO.File]::WriteAllBytes("C:\Downloads\powershell.pfx", [Convert]::FromBase64String($cert.p12Data))
```

<u>Search for certificates</u>

Search based on expiry dates:

```powershell
$certs = search -validToFrom "2026-05-02T11:00" -validToTo "2026-05-02T13:00"
```
Search based on issued dates:

```powershell
$certs = search -validFromFrom "2026-05-02T11:00" -validFromTo "2026-05-10T13:00"
```

Search for all certificates that have "test" including in their DN:

```powershell
$certs = search -subjectDn "test"
```

Search for all certificates issued by CN=Certdog Test Issuing CA, O=Krestfield

```
$certs = search -issuerDn "CN=Certdog Test Issuing CA, O=Krestfield"
```

Find all active certificates:

```powershell
$certs = search -status "active"
```

Searches return at most the number of certificates set by certdog's ``certs.maxtoreturn`` setting. From version 2.0, ``-all`` returns every match, by fetching them a page at a time (these results leave out each certificate's PEM, which ``Get-Cert`` returns):

```powershell
$certs = Search-Certs -status "active" -all
```

Find all active certificates, issued in the last 30 days:

```powershell
$now = Get-Date
$nowStr = $now.ToString("yyyy-MM-ddTHH:mm")
$30daysAgoStr = $now.AddDays(-30).ToString("yyyy-MM-ddTHH:mm")
$certs = search -validFromFrom $30daysAgoStr -validFromTo $nowStr -status "active"
```

List the [ADCS Agents](adcsagent.html) and whether they are connected (from version 2.0):

```powershell
Get-RemoteAgents | Format-Table -Property id, name, fqdn, status, connected, agentVersion
```

Create a registration code for a new ADCS Agent. The code returned is entered when installing the agent:

```powershell
(New-AgentRegistrationCode -name "ADCS agent on CA2").code
```

Approve an ADCS Agent. The key fingerprint must be provided, and must be the fingerprint displayed on the agent's own server:

```powershell
Approve-RemoteAgent -id 6751a2f0b7c84e1d9a3f5c22 -keyFingerprint "7D31 E09B 4A1C 88F2 0B6D 93E4 5C7A 12FF 6E08 B4D1 C3A9 7F25 E610 9D4B A852 52AA"
```

Display the status of [certificate synchronisation](adcs_certificate_sync.html) for a Microsoft CA Certificate Issuer, and start a synchronisation:

```powershell
Get-AdcsSyncStatus -issuerId 617a6c684eaeb271fa97d556
Start-AdcsSync -issuerId 617a6c684eaeb271fa97d556
```

### Using the pipeline (from version 2.0)

Commands that act on one item by its id take it from the pipeline, so the results of one command can be passed to the next:

```powershell
Search-Certs -subjectDn "www.example.com" | Get-CertAsPEM
```

Commands that delete or revoke support ``-WhatIf``, to show what they would do without doing it, and ``-Confirm``, to ask first. They never ask unless ``-Confirm`` is given, so scripts are not stopped:

```powershell
Search-Certs -status expired | Remove-Cert -WhatIf
Search-Certs -subjectDn "CN=old.example.com" | Revoke-Cert -reason superseded -Confirm
```

### Errors in scripts (from version 2.0)

A command that fails writes a PowerShell error that names the command and gives certdog's own message, for example ``Request-Cert failed (422): No CA found with name 'TLS'``. To stop a script at the first error, use ``-ErrorAction Stop`` or set ``$ErrorActionPreference``, and catch it with ``try``/``catch``:

```powershell
$ErrorActionPreference = "Stop"
try
{
    $cert = Request-Cert -caName "TLS Certs" -dn "CN=www.example.com" -csrGeneratorName "RSA Generator" -p12Password $password
}
catch
{
    Write-Host "The request failed: $_"
}
```

### Calling any API endpoint (from version 2.0)

``Invoke-CertdogApi`` calls any certdog API endpoint with the current login, for anything the module has no command for. The endpoints are listed in the API documentation (Swagger):

```powershell
Invoke-CertdogApi -method GET -path "certs/total"
Invoke-CertdogApi -method POST -path "certs/search/page" -body @{ page = 0; size = 50 }
```
