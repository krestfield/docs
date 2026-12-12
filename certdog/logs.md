---
layout: default
title: Logs
parent: Administration
grand_parent: Certdog
keywords: ["logging", "log files", "debug", "diagnostics"]
---

# Logs

Certdog's main logs are stored in the database. From the menu, under **Management**, select **Logs** then **View Logs**. The logs are displayed, time ordered with the most recent topmost

## View Logs

<img src="./images/logs1.png" alt="View Logs" style="zoom:50%;" />

From version 2.0 the page is **live** as soon as it opens: it refreshes itself and shows *Live* with the time it was last updated. The bar above the list holds:

* **Show last** - how far back to show (e.g. 1 day)
* **Refresh every** - how often the page refreshes
* **Pause** / **Resume** - stop and restart the refreshes. The bar shows *Paused* while they are stopped
* **Refresh now** - refresh straight away

Type in the box above the list to filter the entries shown by message, source, level or user. Click a column heading to sort by it

The automatic refreshes do not count as activity, so leaving the page open does not keep your session alive: you are still signed out after the *API Key Inactive Timeout* (see [Settings](settings.html)). If a refresh fails, the error is shown in the page

## Search Logs

To find specific log entries, select **Search Logs** under **Logs** in the menu

<img src="./images/logs2.png" alt="Search Logs" style="zoom:50%;" />

Set the filters, then click **Search** (or press **Enter**). The search also runs when the page opens

* **Time** - *Last 15 minutes* up to *Last 30 days*, counted from when **Search** is clicked, or **Custom range** to enter a **From** and **to** time (in your local time)
* **Levels** - click the levels to include: **Debug**, **Info**, **Warn**, **Error** and **Fatal**. At least one must be chosen
* **User** and **Source** - optional
* **Message** - optional. Finds entries whose message contains this text. It is plain text and ignores case

Click **Reset** to return the filters to their defaults

Up to 1,000 entries are returned. If there are more, the page says so: narrow the search to see them all. Type in the box above the results to filter the entries found

Click **Download** to download the entries found as **CSV** or **JSON**

## Additional Logs

### log4j2

Certdog also utilises [log4j2](https://logging.apache.org/log4j/2.x/). This enables logging to numerous sources including file, syslog, databases etc.  

The default configuration logs to a file located here:

``[certdog install]\logs\certdog.log``

This file is configured to rollover every day or when the file reaches 100Mb. This is configured in the **log4j2.xml** file here:

``[certdog install]\config\log4j2.xml``

Separate files are also written for some services, in the same folder: e.g. ``certdogocsp.log`` (OCSP responder), ``certdogacme.log``, ``certdogscep.log``, ``certdogest.log`` and ``certdogrevmon.log`` (each [Revocation Monitor](revocation_monitor.html#log-file) check, for tools such as Splunk)

This file may be updated as required. Refer to the [log4j2.xml documentation](https://logging.apache.org/log4j/2.x/) for more information

### Container Log

The default container used by Certdog is Apache Tomcat. This outputs several logs to ``[certdog install]\apache\logs``

The most useful in debugging Certdog related issues is the ``catalina.* `` log file (e.g. catalina.out or catalina.2021-12-22.log etc)

Refer to Tomcat documentation should you wish to configure this logging further
