---
layout: default
title: What Version of Certdog
parent: Administration
grand_parent: Certdog
keywords: ["version number", "check version", "which version"]
---

# What Version of Certdog am I Running

### UI and API Versions

From the main user interface, when logged in you will see the version displayed in the footer:

<img src=".\images\footer.png" alt="image-20210111165711454" style="zoom: 80%;" />

To obtain further details, select **Settings > General** (under **Management**) from the menu. System Information will be displayed as follows:

<img src=".\images\system_info.png" alt="image-20210111165904651" style="zoom:80%;" />

### The VERSION File

From version 2.0, each installation has a file called ``VERSION`` in its installation folder (e.g. ``C:\certdog\VERSION`` on Windows or ``/opt/certdog/VERSION`` on Linux). It holds the version of certdog installed, for example:

```
2.0.0
```

This can be read without logging in or starting certdog, for example by scripts and monitoring tools:

```powershell
Get-Content C:\certdog\VERSION
```

```bash
cat /opt/certdog/VERSION
```

The installer and the upgrade script keep it up to date. On Windows, the version is also displayed in *Apps & features* (**Krestfield Certdog**). Installations of version 1.17 and earlier do not have this file

### Database Version

Open a PowerShell window as Administrator and navigate to your installation folder  

Navigate into the ``mongodb\bin`` folder

Start the mongo shell by typing ``.\mongo.exe -tls`` (Note: If your database SSL certificate is not trusted by the system you will need to run: ``.\mongo.exe -tls -tlsAllowInvalidCertificates``)

Once the shell has connected, type ``db.version()`` and press **Enter**:

```powershell
PS C:\Program Files\Krestfield\certdog\mongodb\bin> .\mongo.exe -tls -tlsAllowInvalidCertificates
MongoDB shell version v4.4.1
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("2fe5acd6-b1a7-4246-aa85-8877bfce36a4") }
MongoDB server version: 4.4.1
replocal:PRIMARY> db.version()
4.4.1
replocal:PRIMARY>
```

This will display the database version. In the example above this is **4.4.1**

### ADCS Agent Version

From version 2.0, the version of each [ADCS Agent](adcsagent.html) is displayed in certdog. Select **Agents** from the menu. The **Version** column displays the version of each agent  

On the agent's server, the version is also displayed by running the following from the ``adcs-agent`` folder (on the certdog server, ``.\configure-adcs-agent.ps1 -Status`` from the ``install`` directory):

```powershell
.\configure-certdog-adcs-agent.ps1 -Status
```

Or, from *Add or remove program*s, search for **Certdog** under *Apps & features* and click on the **Certdog ADCS Agent**  

### ADCS Driver Version

For the legacy [ADCS Driver](adcsdriver.html):  

From *Add or remove program*s, search for **Certdog** under *Apps & features*  

 Click on the **Certdog ADCS Driver** and the version should be displayed  

Alternatively, from a PowerShell window, type the following:  

```
Get-WmiObject Win32_Product | select Name,Version
```

Which should then display something like the following:  

```
Name                                                           Version
----                                                           -------
Certdog ADCS Driver                                            1.5.0
Microsoft Visual C++ 2019 X64 Additional Runtime - 14.28.29325 14.28.29325
Microsoft Visual C++ 2019 X64 Minimum Runtime - 14.28.29325    14.28.29325
Certdog Service                                                1.3.0
```
