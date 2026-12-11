---
layout: default
title: Installation
parent: Installation & Upgrading
nav_order: 20
grand_parent: EzSign
---
# EzSign Installation

The software is delivered as a zip file for Windows and a gzip (tar.gz) file for Linux. Unpack the installation file to a location of your choice

On **Linux**, e.g. to unpack into ``/opt``:

```
tar -xzf ezsign-X.Y.Z.tar.gz -C /opt
```

This creates ``/opt/ezsign-X.Y.Z``. To list the contents without unpacking them, use ``tar -tzf ezsign-X.Y.Z.tar.gz``. The scripts in ``EzSignServer/bin`` are already executable

On **Windows**, right-click the zip file and select **Extract All...**, or in PowerShell:

```
Expand-Archive -Path .\ezsign-X.Y.Z.zip -DestinationPath C:\EzSign
```

The installation files are organised as follows:

```
[Installation Folder]/ezsign-X.Y.Z/EzSignClient
[Installation Folder]/ezsign-X.Y.Z/EzSignServer
```

(Where X.Y.Z is the version number e.g. ezsign-4.6.0)

The EzSignClient folder (or just the ezsign-client-X.Y.Z.jar file) should be copied to all clients that will be accessing the server

 Within the EzSignClient folder there are the following directories

* /doc – contains EzSignClient documentation
* /lib – contains the EzSignClient jar files
* /samples – contains client samples

 Within the EzSignServer folder there are the following directories

* /bin – scripts to start, stop and manage the server

* /doc – contains this document

* /lib – the EzSignServer libraries

* /logconf – contains the logging (log4j2.xml) configuration file

* /logs – the default location for log files

* /samples – contains sample configurations

### Java

EzSign needs Java 8u241 or later

**Windows:** the Windows version includes a Java runtime, and the scripts use it by default. To use your own Java instead, edit ``envs.bat`` in the ``EzSignServer\bin`` folder and set ``JAVA_HOME`` to your JDK/JRE installation folder e.g.

```
set JAVA_HOME=C:\Program Files\Java\jdk-21
```

**Linux:** the Linux version does not include a Java runtime, so install Java first (e.g. your distribution's OpenJDK package). The scripts use, in this order:

1. ``JAVA_HOME``, if it is set in ``envs.sh`` (in the ``EzSignServer/bin`` folder) or in the environment
2. Otherwise, the ``java`` found on the ``PATH``

To set it in ``envs.sh``, point ``JAVA_HOME`` at the JDK/JRE installation folder (the folder containing ``bin/java``) e.g.

```
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk
```

``envs.sh`` files from versions before 4.6.0 set ``JAVA`` rather than ``JAVA_HOME``. This is still accepted

To check which Java will be used:

```
echo $JAVA_HOME
java -version
```

The account used to run the server must have permissions to access the ``EzSignServer`` folder and be able to execute the scripts (located in the /bin directory) and jar files (located in the ``/lib`` directory). The account must also have read/write access to the keystore location (see the Key Store Files section later)

Client applications must be able to access the jar files located in the ``EzSignClient/lib`` folder

### The lib folder and upgrades

When upgrading to version 4.6, see also [Upgrading to EzSign 4.6](ezsign_upgrading_to_4.6.html) for the changes you are most likely to notice

The server scripts (including the Management Tool scripts) load **every** jar in the ``EzSignServer/lib`` folder. If two jars contain the same class at different versions, either copy may be loaded, which shows later as an error such as ``NoSuchMethodError`` or ``NoClassDefFoundError``. To avoid this:

* When upgrading, **replace** the whole ``EzSignServer/lib`` folder with the new one rather than copying the new jars into it, so no jar from the old version is left behind
* Do not copy other jars into ``EzSignServer/lib``. In particular the EzSign client jar (from ``EzSignClient/lib``) is for client applications and is not needed by the server

From version 4.6.0 the server and the Management Tool check for this when they start. Each class found in more than one jar with different contents is logged as an error by the server (and printed as a warning by the Management Tool), naming the jars, so the out of date jar can be removed. By default the server still starts; set ``server.failOnClasspathConflicts=true`` to stop it starting instead. The server also logs the EzSign version and the jar it was loaded from

For nCipher HSMs the account running the server must have access to the nCipher ``kmdata/local`` folder. This is usually achieved by adding the user to the ``nfast`` group
