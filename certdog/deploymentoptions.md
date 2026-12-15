---
layout: default
title: Deployment Options
parent: Getting Started
nav_order: 40
grand_parent: Certdog
---
# Deployment Options

certdog can be deployed on

* Windows Server 2016
* Windows Server 2019
* Windows Server 2025
* Windows 11
* Linux (including RedHat, Debian and Ubuntu)
* A Docker Image
* A Kubernetes Cluster

However, the ADCS agent (the interface to the Microsoft CA) can only be deployed on the Windows Server platforms

### Single Server Installation

There are several options available when deploying certdog, the simplest is to install all components on the same Windows server:

<img src="./images/deployment-single-server.png" alt="certdog, its database and the ADCS Agent on a single Windows server" style="width: 100%;" />

This is the default installation. The ADCS Agent runs on the same server and connects to certdog over HTTPS, just as it would from another server. If the host is in the same domain as your Microsoft CA, then the agent will be able to access it. Other CAs (e.g. EJBCA) will also be accessible as long as network rules allow  

In the diagrams on this page, each arrow points from the component that opens the connection  

### Single Server - Multiple ADCS Instances

The host does not need to be in the same domain (or any domain), nor on the same operating system as the Microsoft CA.  It can access CAs in other and multiple Microsoft domains, as shown below:

<img src="./images/deployment-multiple-domains.png" alt="certdog on a Linux host with ADCS Agents in two separate domains connecting out to it" style="width: 100%;" />

In this example, the host is a Linux machine.  Domains 1 and 2 would be two separate active directory domains, that may or may not have a trust relationship

For each domain, an [ADCS Agent](adcsagent.html) is deployed onto a server that is in the same domain as the CA. This can be a separate server (Server 1 in Domain 1) or the CA server itself (CA Server 2 in Domain 2)  

From version 2.0 the ADCS Agent connects out to certdog over HTTPS. The servers the agents run on therefore only need to be able to reach the certdog host on its HTTPS port (443 by default). No inbound ports need to be opened on those servers and the agents do not need access to the database  

If you are using the legacy [ADCS Driver](adcsdriver.html) instead, it connects directly to the database, so outgoing ports (by default these are 27017, 27018 and 27019) from the servers it runs on would need to be opened to the Linux host. New installations should use the agent  

### Multi Server Load Balanced

The main components can all easily be split across several servers for load-balancing and redundancy

<img src="./images/deployment-load-balanced.png" alt="Several certdog servers behind a load balancer, a dedicated integration server and a MongoDB replica set" style="width: 100%;" />

Users reach certdog through a load balancer (or DNS) that shares requests between the certdog servers (Server 1 and Server 2). More servers can be added as needed, as long as each can access the database  

In the example above, there is also a server dedicated to integration API calls (Server 3), e.g. from your own applications, PowerShell or shell scripts, so that heavy API use does not slow down the users  

The ADCS Agent connects to the address of the load balancer, so that it can reach whichever certdog server is available. More than one agent can be installed and selected for a Certificate Issuer, so that the loss of one agent does not stop requests to the Microsoft CA  

The database can be clustered as a MongoDB replica set and hosted across multiple servers...or in the cloud

For steps to configure a setup such as this, see [here](certdog_ha_config.html)

### Cloud and On Premises

The examples given above can be applied to cloud as well as on-premises and other hosted services, for example:

<img src="./images/deployment-cloud-and-on-premises.png" alt="certdog in Azure, its database in MongoDB Atlas on AWS, an ADCS Agent on premises and a hosted EJBCA" style="width: 100%;" />

In this example you have the database located in AWS. MongoDB offer the Atlas service, which allows for clustering, monitoring and access controls

certdog itself could also run in AWS or, as shown above, in Azure  

Your on-premises Microsoft CAs are reached through the ADCS Agent. As the agent connects out to certdog, no inbound firewall rules are needed on the on-premises network. You can also use hosted CA services, such as a hosted EJBCA

### Central certdog with RA certdogs

From version 2.0 one certdog can act as a Registration Authority (RA) for another. A central certdog in a protected network holds the connections to the CAs. Other certdogs, e.g. in a DMZ, a cloud subscription or a business unit, have their own users and settings and request certificates from the central certdog through its REST API, with no access to the CAs themselves  

<img src="./images/ra-mode-overview.png" alt="Central certdog with RA certdogs" style="zoom: 50%;" />

See [Using Certdog in RA Mode](certdog_ra_mode.html)  

## Summary

Deployment of certdog is flexible in order to fit in with any environment, options are not limited to those mentioned above  

For the CPU, memory and disk to give each server, see [Recommended Hardware](hardware_requirements.html)

If you wish to discuss your requirements with us, drop us a line at 

[support@krestfield.com](mailto:support@krestfield.com)
