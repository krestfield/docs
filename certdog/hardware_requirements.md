---
layout: default
title: Recommended Hardware
parent: Getting Started
nav_order: 45
grand_parent: Certdog
keywords: ["hardware", "sizing", "requirements", "CPU", "memory", "RAM", "disk space", "performance", "tuning", "MongoDB cache", "cacheSizeGB", "WiredTiger", "slow", "heap", "Xmx"]
---

# Recommended Hardware

> From version: 2.0.0

certdog is light on resources and fast. A single, modest server comfortably manages a million certificates: in
our tests with 1,000,000 certificates on a 4-core machine, the certificates view opens, pages and searches in
**1 to 8 milliseconds**. Most of the work is done by indexes in the database, which certdog creates and maintains
itself, so there is nothing to tune for a typical installation.

This page gives the hardware we recommend for 1,000, 100,000 and 1,000,000 certificates, the one setting worth
knowing about as you grow (the database cache), other tuning options, and how to find the cause if certdog ever
feels slow.

## At a glance

These figures are for one server running certdog and its database (the default installation). They include the
operating system.

| | **Up to 1,000 certificates** | **Up to 100,000 certificates** | **Up to 1,000,000 certificates** |
|---|---|---|---|
| **CPU** | 2 cores | 4 cores | 4 to 8 cores |
| **Memory (RAM)** | 4 GB (8 GB on Windows Server) | 8 GB | 16 GB |
| **Database cache** | The default | The default | At least 4 GB (the default on a 16 GB server is about 7.5 GB) |
| **Free disk space for certdog** | 10 GB | 20 GB | 50 GB |
| **Disk type** | Any | SSD recommended | SSD |

* **CPU.** certdog uses very little CPU while it serves pages and searches. More cores help when many clients
  request certificates at the same time (for example ACME, SCEP or EST clients renewing in bulk), and when
  certdog generates key pairs for users (larger RSA keys take a moment of CPU each)
* **Memory.** The database keeps the data it uses most in memory (its *cache*, see below), and certdog's own
  service (Java) needs 1 to 4 GB. The rest is for the operating system
* **Disk space.** Each certificate takes about **4 KB** in the database, including its indexes, so a million
  certificates need about **4 GB**. The figures above leave plenty of room for growth, the logs (which are also kept
  in the database), [backups](backup.html) and upgrades
* **Disk type.** With the database cache sized as below, almost every search is answered from memory. A fast disk
  (SSD) still helps when certdog starts, when indexes are built and when a search has to read every certificate

{: .note }
> These are recommendations, not limits. certdog runs happily on smaller machines with fewer certificates, and
> you can go well beyond a million certificates by following the same rules: about 4 GB of database cache per
> million certificates, and a few GB more memory for certdog and the operating system. To share the load or for
> high availability, see [Adding Additional Servers](adding_servers.html) and
> [Deployment Options](deploymentoptions.html)

## Size the database cache

certdog stores its data in MongoDB, which uses an in-memory cache (the *WiredTiger cache*) for the data and
indexes it reads most. **When everything fits in the cache, certdog is at its fastest.**

Our rule of thumb is:

> **Give MongoDB about 4 GB of cache per million certificates** (and at least 1 GB)

| Certificates | Database cache needed |
|---|---|
| 1,000 | Under 0.1 GB: the default is plenty |
| 100,000 | About 0.4 GB: the default is plenty |
| 1,000,000 | About 4 GB |
| 2,000,000 | About 8 GB |

By default, MongoDB uses **half of the server's memory minus 1 GB** for its cache (for example, about 7.5 GB on a
16 GB server). So on a server sized as in the table above, **you do not need to change anything**. Set the cache
yourself if:

* The server has less memory than recommended, or runs other software that needs memory, and the default cache is
  smaller than you need
* The server has much more memory than certdog needs and you want to keep it for other things
* MongoDB runs in a container or on a shared host where it cannot tell how much memory it may use

Queries that use an index (the search box, filtering by issuer, the default sort orders, opening a certificate)
stay fast even when the data does not fit in the cache. Queries that have to read every certificate, such as
some query-builder conditions, sorting by other columns and counting dashboard figures, are about **1.5 to 2
times slower** when the data does not fit.

### Check how much data you have

You can see the size of the database with ``mongosh``, the MongoDB shell. The connection details (including the
password of the ``certmanuser`` account) are in the ``spring.data.mongodb.uri`` line of
``config/application.properties`` in the certdog installation folder.

On **Windows**, open PowerShell **as Administrator** (only administrators can read ``application.properties``):

```powershell
cd C:\certdog\mongodb\bin
.\mongosh.exe "mongodb://certmanuser:<password>@127.0.0.1/certman?tls=true" --tlsAllowInvalidCertificates
```

On **Linux**:

```bash
mongosh "mongodb://certmanuser:<password>@127.0.0.1/certman?tls=true" --tlsAllowInvalidCertificates
```

Then, in ``mongosh``:

```javascript
// The number of certificates
db.certificates.estimatedDocumentCount()

// The size of the data and indexes, in GB
db.stats(1024 * 1024 * 1024)
```

Add ``dataSize`` and ``indexSize`` from the output: if the database cache is at least this size, all of
certdog's data fits in memory. Type ``exit`` to leave ``mongosh``.

### Set the cache on Windows

The database runs as the **Krestfield Certdog Database** service (``CertdogDB``), and its configuration file is:

```
[certdog install]\mongodb\bin\mongod.cfg
```

1. Open PowerShell **as Administrator** and stop certdog, then its database:

   ```powershell
   Stop-Service "Krestfield Certdog Service"
   Stop-Service CertdogDB
   ```

2. Make a copy of ``mongod.cfg`` (e.g. ``mongod.cfg.bak``), then open ``mongod.cfg`` in a text editor (e.g.
   Notepad, run as Administrator)

3. Find the ``storage:`` section and add the ``wiredTiger`` lines below the ``dbPath`` line, with the cache size you
   want in GB (here, 4 GB). Indent with spaces, not tabs, exactly as shown:

   ```yaml
   storage:
      dbPath: C:\certdog\mongodb\dbfiles
      wiredTiger:
         engineConfig:
            cacheSizeGB: 4
   ```

   Leave the ``dbPath`` line as it is in your file. ``cacheSizeGB`` can be a decimal, e.g. ``1.5``

4. Start the database, then certdog:

   ```powershell
   Start-Service CertdogDB
   Start-Service "Krestfield Certdog Service"
   ```

   If the database does not start, the problem is usually the indentation in ``mongod.cfg``: the reason is at the
   end of ``[certdog install]\mongodb\mongod.log``. Correct the file (or restore your copy) and start it again

5. Check the size the database is using. It is written to its log each time it starts:

   ```powershell
   Select-String -Path C:\certdog\mongodb\mongod.log -Pattern "cache_size=\d+M" | Select-Object -Last 1
   ```

   The line contains e.g. ``cache_size=4096M`` (4 GB)

Upgrades keep your ``mongod.cfg``, including when they upgrade the database.

### Set the cache on Linux

On Linux, certdog uses the system's ``mongod`` service, and its configuration file is ``/etc/mongod.conf``.

1. Stop certdog, then the database:

   ```bash
   /opt/certdog/bin/shutdown-certdog.sh
   sudo systemctl stop mongod
   ```

   (Use your own installation folder in place of ``/opt/certdog``)

2. Make a copy of the configuration, then edit it:

   ```bash
   sudo cp /etc/mongod.conf /etc/mongod.conf.bak
   sudo nano /etc/mongod.conf
   ```

3. Find the ``storage:`` section and add the ``wiredTiger`` lines below the ``dbPath`` line, with the cache size you
   want in GB (here, 4 GB). Indent with spaces, not tabs, exactly as shown:

   ```yaml
   storage:
      dbPath: /var/lib/mongodb
      wiredTiger:
         engineConfig:
            cacheSizeGB: 4
   ```

4. Start the database, then certdog:

   ```bash
   sudo systemctl start mongod
   /opt/certdog/bin/start-certdog.sh
   ```

   If the database does not start, see ``sudo journalctl -u mongod`` and the end of
   ``/var/log/mongodb/mongod.log``. The cause is usually the indentation in ``mongod.conf``

5. Check the size the database is using:

   ```bash
   grep -o 'cache_size=[0-9]*M' /var/log/mongodb/mongod.log | tail -n 1
   ```

certdog's upgrades do not change ``/etc/mongod.conf``.

{: .tip }
> If you have [added servers](adding_servers.html) with a replicated database, set the same cache size on each
> database server, one at a time

## Other tuning options

certdog's defaults suit almost every installation. These are the options worth knowing about.

### certdog's memory (Java heap)

certdog runs in Java, which by default may use up to a quarter of the server's memory. On a server sized as
recommended this is 1 to 4 GB, which is plenty, even for a million certificates. You only need to set it yourself if
the server has a lot of memory and you want to keep it for the database, or if certdog shares the server with
other software.

On **Windows**, create the file ``[certdog install]\tomcat\bin\setenv.bat`` containing (for a maximum of 4 GB):

```bat
set "CATALINA_OPTS=%CATALINA_OPTS% -Xms1g -Xmx4g"
```

On **Linux**, add this line to the end of ``[certdog install]/tomcat/bin/setenv.sh``:

```bash
export CATALINA_OPTS="$CATALINA_OPTS -Xms1g -Xmx4g"
```

Then restart certdog. Upgrades keep both files: on Linux, an upgrade that has a newer ``setenv.sh`` saves it beside
yours as ``setenv.sh.new-<version>`` for you to compare.

{: .note }
> Leave the database most of the memory. On a 16 GB server with a million certificates, for example, a 4 GB
> database cache, a 4 GB maximum for certdog and the rest for the operating system works well

### Dashboards

Counting a dashboard's figures reads every certificate, so certdog keeps each figure it counts. A figure is
counted again in the background when it is more than 60 seconds old, so dashboards open straight away, even with
millions of certificates (see [Dashboards](dashboards.html)). The times are set in
``config/application.properties``:

* ``dashboard.cache.seconds`` (default ``60``): how long a figure is shown as it is
* ``dashboard.cache.stale-seconds`` (default ``86400``, a day): how old a figure can be and still be shown while it
  is counted again

### Searching

The certificates view is built to stay fast at any size:

* The search box matches the **start** of a certificate's common name, subject alternative names, serial number or
  thumbprint, using an index. Searches like this take milliseconds with a million certificates
* Results are fetched a page at a time, and the number of matches is counted up to 10,000. Beyond that the view
  shows *more than 10,000*. You can change this limit with ``certs.page.countlimit`` in
  ``config/application.properties``, but a higher limit makes broad searches slower
* Sorting by the issue or expiry date (the default orders) uses an index. Sorting by other columns, and some
  query-builder conditions (e.g. *contains*), have to read every matching certificate. They still work at a
  million certificates, but take a second or two rather than milliseconds. Narrowing the search first (by issuer,
  team or expiry date, for example) brings them back to milliseconds

### The server

* **Anti-virus.** Exclude the database files from real-time scanning: ``[certdog install]\mongodb\dbfiles`` on
  Windows, ``/var/lib/mongodb`` on Linux. Scanning them slows every write. Excluding the certdog installation
  folder (``tomcat`` in particular) also helps certdog start faster
* **Disk.** Put the database on a local SSD. On Linux, MongoDB recommends the XFS file system for its data
* **Virtual machines.** Reserve the memory for the VM (no ballooning or over-commitment), so that the database
  cache stays in real memory
* **Several servers.** For high availability, or to spread a large number of protocol clients (ACME, SCEP, EST)
  across machines, see [Adding Additional Servers](adding_servers.html)

## Troubleshooting a slow system

If certdog feels slow, these steps find the cause. Work through them in order: most problems are found in the
first three.

### 1. What exactly is slow?

* **One search or page** (e.g. a particular query-builder search or sort order): see
  [step 5](#5-check-the-search-itself)
* **Everything**, including opening a single certificate: see [steps 2 to 4](#2-check-the-server)
* **Issuing or renewing certificates**, while the rest of certdog is fast: see
  [step 6](#6-check-the-certificate-issuers)
* **Starting certdog**: see [step 7](#7-slow-to-start)
* **Only just after an upgrade or a restart**: see [step 4](#4-check-the-indexes)

### 2. Check the server

Look at the CPU, memory and disk while certdog is slow.

* **Windows**: open **Task Manager** (*Performance* tab) or **Resource Monitor** (``resmon``)
* **Linux**: run ``top`` (CPU and memory), ``free -h`` (memory) and ``iostat -x 5`` (disk, from the ``sysstat``
  package)

What to look for:

| You see | Likely cause | What to do |
|---|---|---|
| Memory nearly full, or the server using its page file / swap | Not enough memory for the database cache, certdog and the operating system | Add memory, or [size the database cache](#size-the-database-cache) to fit |
| Disk busy (e.g. *Highest active time* near 100%, or a high ``%util`` in ``iostat``) | The database is reading from disk because its data does not fit in the cache | [Size the database cache](#size-the-database-cache), use an SSD |
| CPU busy, mostly ``mongod`` | Searches that read every certificate (see [step 5](#5-check-the-search-itself)) | Narrow those searches, or add cores |
| CPU busy, mostly ``java`` | Many requests at once (e.g. bulk ACME/SCEP/EST renewals), or key generation | Add cores, or spread the clients over [more servers](adding_servers.html) |
| CPU busy, mostly anti-virus | Real-time scanning of the database files | Exclude them (see [The server](#the-server)) |

### 3. Check the database cache

Compare the size of the data with the size of the cache: see
[Check how much data you have](#check-how-much-data-you-have) and step 5 of setting the cache on
[Windows](#set-the-cache-on-windows) or [Linux](#set-the-cache-on-linux). If ``dataSize`` plus ``indexSize`` is
larger than the cache, increase the cache (and the server's memory if needed).

### 4. Check the indexes

certdog builds any database indexes it needs in the background each time it starts (see
[Add Database Indexes](add_db_indexes.html)). After an upgrade to a version with new indexes, searches can be slower
for a minute or two while they are built: a million certificates take about a minute.

To see what was done, open **Logs** > **Search Logs**, set **Message** to ``database index`` and click **Search**.
You will see entries such as *Created database index ...*. An entry *Unable to create database index ...* means an
index is missing: the entry gives the reason. Restart certdog once it is resolved.

### 5. Check the search itself

MongoDB writes any operation that takes more than 100 ms to its log as a *Slow query*. These show which searches
take the time.

On **Windows**:

```powershell
Select-String -Path C:\certdog\mongodb\mongod.log -Pattern '"Slow query"' | Select-Object -Last 20
```

On **Linux**:

```bash
grep '"Slow query"' /var/log/mongodb/mongod.log | tail -n 20
```

Each entry includes the collection (``"ns":"certman.certificates"``), the query, ``"durationMillis"`` (how long it
took) and ``"planSummary"``. A ``planSummary`` of ``COLLSCAN`` means the query read every document.

A few slow entries for broad searches, dashboard counts at night or reports are normal. If an everyday search is
slow:

* Use the search box (it matches the start of names, serial numbers and thumbprints) or the issuer, team and expiry
  filters, which use indexes, rather than *contains* conditions
* Sort by the issue or expiry date, then narrow the search before sorting by other columns
* If a search you need every day stays slow, let us know at <support@krestfield.com> with the *Slow query* entry:
  we can usually add an index for it

### 6. Check the certificate issuers

When certdog issues a certificate from another CA (Microsoft AD CS, EJBCA, HashiCorp Vault or another certdog), most
of the time is spent waiting for that CA. If issuing is slow but the rest of certdog is fast, open **Logs** >
**View Logs** while you issue a certificate and look at the times of the entries for the request. Then check the
network to the CA and the CA itself (for AD CS, the [ADCS Agent](adcsagent.html) and the CA server).

### 7. Slow to start

How long certdog takes to start depends on the server's processors and disk. On a slow disk, or with anti-virus
scanning Tomcat's files, it can take a few minutes: see [Installation Troubleshooting](install_troubleshooting.html) for how to give it more time
(``config\starttimeout.conf``), and exclude the folders as described in [The server](#the-server). The first
dashboard view after a start counts its figures, so it can take a moment longer than later views.

### 8. Run the health check (Windows)

The [Health Check](health_check.html) (``bin\Test-CertdogHealth.ps1``) checks certdog's own certificates, the size
of its logs and the free disk space, and reports anything that needs attention. A full disk slows everything down.

### Still slow?

Collect the logs with ``bin\collect-log-files.ps1`` (Windows), and send them to <support@krestfield.com> with:

* The number of certificates and the output of ``db.stats(1024 * 1024 * 1024)`` (see
  [Check how much data you have](#check-how-much-data-you-have))
* The server's CPU cores, memory and disk type
* What is slow, and since when
* Any *Slow query* entries from ``mongod.log``

We are happy to help get the best from your installation.
