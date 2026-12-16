---
layout: default
title: Demo QuickStart Setup Guide
parent: Getting Started
nav_order: 20
grand_parent: Certdog
---

# Demo QuickStart Setup Guide

> From version: 1.8.0

## Pre-Requisites

* An internet connection (as additional components may be downloaded)
* .NET Framework 4.8 or later (needed by the certdog Windows service. It is included in Windows 11 and Windows Server 2022/2025; Windows Server 2019 needs it installing)
* Administrator privileges  
* Windows Server 2019/2022/2025
* Windows 11

## Download

1. Locate the file to download from [here](download-locations.html)

2. For Windows environments, right click the zip file (e.g. ``certdogfree_v1100.zip``), choose **Properties** and tick the **Unblock** check box (if present). Depending on your security settings, this will prevent several prompts when running the scripts  

3. Unzip to a location on your drive e.g. if you unzip to ``C:\`` you will end up with a directory **C:\certdogfree** (but you can place this anywhere on your system)

For Linux install instructions, see [Linux Installation](linux_installation.html)

## Installation

Open a PowerShell as **Administrator**, navigate to the **certdogfree\install** directory and run:

```powershell
.\install-demo.ps1
```

Login with the *username* and *password* that will be displayed at the end of the installation

Note that the installation makes its own TLS certificate, issued by a root CA made for this installation, which your browser will not trust. You can replace it with a certificate from your own CA (see [Managing Certdog's Own Certificates](manage_certificates.html)) or, for a demo, trust the root from here: ``.\certdogfree\config\sslcerts\tls_root.cer`` (before version 2.0: ``dbssl_root.cer``, issued for 127.0.0.1)

If you hit any issues, see the troubleshooting guide [here](install_troubleshooting.html)

Full Documentation: [https://krestfield.github.io/docs/certdog/certdog.html](https://krestfield.github.io/docs/certdog/certdog.html)
