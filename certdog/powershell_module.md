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

Open a PowerShell window as Administrator  

Navigate to ``[certdog install]\bin`` e.g. ``c:\certdog\bin``

Import the module:

```powershell
Import-Module .\certdog-module.psm1
```

To view the available commands run:

```powershell
Get-Command -Module certdog-module
```

Login with:

```powershell
login -username [username] -password [password]
```

Or just type ``login`` to be prompted

Alternatively, provide an API key:

```
Set-ApiToken -token [API Token]
```

See [here](https://krestfield.github.io/docs/certdog/users.html#api-tokens) for details on obtaining an API token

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

Then save as a PFX

```powershell
Set-Content -Path C:\Downloads\powershell.pfx -Value $cert.p12Data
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

Find all active certificates, issued in the last 30 days:

```powershell
$now = Get-Date
$nowStr = $now.ToString("yyyy-MM-ddTHH:mm")
$30daysAgoStr = $now.AddDays(-30).ToString("yyyy-MM-ddTHH:mm")
$certs = search -validFromFrom $30daysAgoStr -validFromTo $nowStr -status "active"
```

List the [ADCS Agents](adcsagent.html) and whether they are connected (from version 1.18):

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

