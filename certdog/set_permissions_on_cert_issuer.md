---
layout: default
title: Set Permissions on a Certificate Issuer
parent: Certificate Issuers
grand_parent: Certdog
---

# Set Permissions on a Certificate Issuer

This guide details how you set permissions for a user on a *Certificate Issuer*  

A user that has permissions on an issuer is able to request and revoke certificates from that issuer  

You must be an Administrator (or have a role that permits managing teams e.g. *User Manager*) to perform this step. If you are not then you must request that an Administrator update your account with the required permissions, as detailed below

Permissions on Certificate Issuers are granted via Teams. There are three options to gain the required permissions:

1. Add the user to a Team that already has the required *Certificate Issuer* configured

   To add a user to an existing team, see the section *Add a User to a Team* [here](teams.html)

2. Create a new team and then add the user to this team

   See [here](teams.html) for details on how to create a new team

3. Update an existing Team to include the Certificate Issuer, then add the user to this team. Details on this are below:

From the menu select **Users & Access**, then **Teams** (before version 2.0: **Teams**)

Click on the *team* you wish to update and click **View/Edit**

<img src="./images/teams_list_actions.png" alt="The Teams list" style="zoom:40%;" />

Select the required **Certificate Issuers** in the *Permitted Certificate Issuers* section and click **Update**

<img src="./images/teams_edit_issuers.png" alt="Permitted Certificate Issuers when editing a team" style="zoom:40%;" />

Now any members of this team will be able to manage certificates for the certificate issuers chosen. What they can do with those certificates (e.g. request, renew or revoke) is determined by the team's [Roles](roles.html). The *Effective permissions* panel shows what the team's roles allow
