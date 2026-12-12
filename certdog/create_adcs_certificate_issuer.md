---
layout: default
title: Create an ADCS Certificate Issuer
parent: Certificate Issuers
grand_parent: Certdog
keywords: ["ADCS", "AD CS", "Microsoft CA", "Active Directory Certificate Services", "Windows CA", "ADCS Agent", "pending", "CA manager approval"]
---
# Create an ADCS Certificate Issuer

> From version: 2.0.0  
> This guide describes creating a Certificate Issuer that uses the [ADCS Agent](adcsagent.html). For versions before 2.0, or if you are still using the legacy ADCS Driver, see [Create an ADCS Certificate Issuer (Legacy Driver)](create_adcs_certificate_issuer_legacy.html)

This guide describes how to create a Certificate Issuer for a Microsoft ADCS (Active Directory Certificate Services) instance  

A Certificate Issuer ties the following configuration items together, such that a user can then request certificates by just specifying the Issuer name:  

1. An ADCS Instance  
   The actual Microsoft CA instance that will issue the certificate
2. An ADCS Certificate Template  
   This is the template on the ADCS system that you wish to obtain certificates from
3. One or more ADCS Agents  
   The agents that are able to reach the CA
4. A Credential (optional)  
   This is an account on the system. It may be a service account or a user account. If no credential is selected, the account the agent runs under is used

Once these items have been configured as a Certificate Issuer, users with permissions may then request certificates from the UI or API  

### Pre-Requisites

* You must have an instance of ADCS installed in a domain

* The [ADCS Agent](adcsagent.html) must be installed onto a machine that can reach the ADCS instance (normally a machine in the same domain, or the CA server itself) and must be **approved** and **connected**  

   To check, select **Agents** from the menu. See [Managing Agents in Certdog](adcsagent.html#managing-agents-in-certdog)

* You must have an account with the correct permissions for the Microsoft certificate template you wish to target  
  
   The template must be configured with the correct permissions to allow the account to enrol for a certificate  
   For more information see [Setting Microsoft ADCS Template Permissions](https://krestfield.github.io/docs/pki/setting_adcs_template_permissions.html)  

   This may be an account configured as a Credential in certdog (step 1 below) or the account the agent runs under. See [Service Account](adcsagent.html#service-account) for the options

### 1. Create a Credential

   Skip this step if you already have a credential created, or if the agent runs under an account that has the permissions on the CA.  If not, follow the guide on creating a credential [here](credentials.html)  

   The credential you create must be for an account that has the correct permissions on the CA and template. See [Setting Microsoft ADCS Template Permissions](https://krestfield.github.io/docs/pki/setting_adcs_template_permissions.html)  

   The account should also be a service account. See [here](https://krestfield.github.io/docs/certdog/configure_logon_as_a_service.html) for details on assigning the correct permissions for a service account  

### 2. Create a Certificate Issuer

   Select **Issuers & CAs** > **Certificate Issuers** from the menu  

<img src="./images/issuers_list.png" alt="The Certificate Issuers page" style="zoom:50%;" />

   Click **Add New Issuer**  

<img src="./images/issuer_type_cards.png" alt="Choosing the type of issuer" style="zoom:50%;" />

   Choose the **Microsoft CA** card and click **Next** (before version 2.0, select **Microsoft CA** from the drop down)  

<img src=".\images\adcs-issuer-connection.png" alt="The Microsoft Certificate Issuer form" style="zoom: 50%;" />

Enter a **Name** for this issuer - this will be the name referenced when requesting certificates  

Enter the CA **Configuration**. This is the value returned for Config when ``certutil`` is run on a machine in the same domain as the CA. E.g. Opening a command prompt and typing ``certutil`` will return something like the following:  

![image-20210620094957527](./images/ms-ca-certutil.png)

In this case the value that would be entered for **Configuration** is ``IssuingCA.int.krestfield.com\Krestfield CA``  

Select the **Credential** that has the permissions for the CA and template you are configuring. The Credential must have enrol permissions on the selected template. If the agent itself runs under an account that has these permissions, select *No Credential (use local agent account)*  

For **Connection** select **ADCS agent**. This is the default when an approved agent is available  

(The other option, *Legacy ADCS driver*, is for systems still using the [ADCS Driver](adcsdriver.html). See [Create an ADCS Certificate Issuer (Legacy Driver)](create_adcs_certificate_issuer_legacy.html))

For **Agents**, select the agent(s) that are to process the requests for this CA. Each agent shows whether it is currently connected  

* Only agents that have been *approved* are listed. If no agent is shown, select **Agents** from the menu and approve the required agent
* If more than one agent is selected, any one of them that is connected and free will process each request. Selecting two agents that can both reach the CA means requests continue to be processed if one is unavailable
* Only select agents that can reach this CA

**Approve Pending Requests** decides what happens when the CA does not issue a certificate straight away but holds the request until a CA manager approves it. This only applies to templates configured to require *CA certificate manager approval*:

* **On**: the agent approves the request itself, so the certificate is issued at once. The account being used needs the *Issue and Manage Certificates* permission on the CA
* **Off** (the default for a new issuer): the request is left for a CA manager to approve at the CA. The requester is told the request is waiting and is notified when the certificate has been issued

See [Requests that require CA Manager Approval](#requests-that-require-ca-manager-approval) below for more details. If none of your templates require CA manager approval, this setting has no effect  

Click the **Get Available Templates** button. A request for templates will now be made, via one of the selected agents, to the CA referenced in the configuration using the credential specified  

<img src=".\images\adcs-issuer-template.png" alt="Selecting the template" style="zoom: 50%;" />

If successful, the templates will be displayed. Select from the drop-down which template you wish to configure with this issuer  

If this fails, the error returned from the agent or the CA will be displayed. See [Troubleshooting](adcsagent.html#troubleshooting)  

<img src=".\images\adcs-issuer-options.png" alt="The remaining options" style="zoom: 50%;" />

**Allow DN Requests** allows users to request certificates from this issuer by just providing a DN, with certdog generating the key and CSR on their behalf. Switch this off if certificates should only be issued from CSRs that users provide  

If you wish to apply any DN restrictions to this issuer, select the **DN Restriction** from the drop down list. See [here](dn_restrictions.html) for details on configuring DN Restrictions  

Under **Authorise Teams**, add the teams that will have access to this Certificate Issuer (or tick **Select All**). Members of these teams will be able to use this issuer, as their teams' [Roles](roles.html) allow. Type part of a name to search the list, then click it (or use the arrow keys and **Enter**) to add it. Click the **x** next to a name to remove it  

For **Permitted CSR Generators** add the CSR Generators that may be used with this issuer when DN requests are allowed, in the same way. See [Create a CSR Generator](create_csr_generator.html)  

<img src="./images/issuer_teams_generators.png" alt="Authorise Teams and Permitted CSR Generators" style="zoom:80%;" />

**Sync Certificates** can be left off for now. It allows the certificates that the CA has issued (including those not requested through certdog) to be imported into certdog automatically. See [Synchronising Certificates from AD CS](adcs_certificate_sync.html)  

Click **Add**  

---

The Certificate Issuer is now ready to issue certificates. Selecting one of the Request options will now display the issuer as a selection  

If you do not see the Issuer as an option, check that you are a member of the Team that has access. See [here](teams.html) for more information on managing teams

If you wish to request a certificate by just providing a DN i.e. with certdog generating the CSR on your behalf, then a *CSR Generator* must also be available. See [Create a CSR Generator](create_csr_generator.html) for more details

### Viewing and Editing the Issuer

Select **Certificate Issuers** from the menu and click the issuer to display its details  

<img src=".\images\adcs-issuer-details.png" alt="Issuer details" style="zoom: 50%;" />

This shows how the CA is reached (the **Connection** and the agents selected), whether pending requests are approved by the agent and whether certificate sync is on  

Click **Edit** to change any of the settings  

## Requests that require CA Manager Approval

A Microsoft certificate template can be configured to require *CA certificate manager approval*. When a certificate is requested from such a template the CA does not issue it. The request is held at the CA (it is shown under *Pending Requests* in the Certification Authority console) until a CA manager issues or denies it  

What certdog does with these requests depends on the issuer's **Approve Pending Requests** setting  

**Approve Pending Requests: On**

The agent approves the request at the CA itself and returns the certificate straight away. To the user there is no difference from any other request  

The account being used (the Credential, or the account the agent runs under) requires the *Issue and Manage Certificates* permission on the CA. If it does not have this permission, the request can not be approved by the agent and is left for a CA manager, as described below  

This is how the legacy ADCS Driver always behaved. Issuers that were created before version 2.0 keep this behaviour when they are switched to the agent  

**Approve Pending Requests: Off**

The request is left at the CA for a CA manager. The user requesting the certificate is told that it is waiting:

<img src=".\images\adcs-waiting-for-ca-approval.png" alt="Waiting For CA Approval" style="zoom: 50%;" />

The *CA request ID* is the request's ID at the Microsoft CA. This is what the CA manager will see in the Certification Authority console  

The request is then listed under **Approvals** > **My Requests**, with a status of *Pending CA Approval*:

<img src=".\images\adcs-pending-my-requests.png" alt="My Requests" style="zoom: 50%;" />

certdog checks with the CA every 5 minutes to see whether the request has been approved. Once a CA manager has issued or denied the request at the CA:

* **Issued**: the certificate is added to certdog in the same way as any other issued certificate (any workflows configured for issued certificates will run). The requester receives a notification and an email
* **Denied**: the requester receives a notification and an email, with the reason provided by the CA

Clicking the request displays its details and two options:

* **Check Now** checks with the CA straight away rather than waiting for the next check
* **Withdraw** stops certdog from following the request. Note that this does not remove the request from the CA. A CA manager should deny the request there

If the request has not been approved or denied after 30 days, certdog stops checking and marks it as *Expired*. The requester is notified  

**Requests from a DN**

When a certificate is requested by providing a DN, certdog generates the private key. Where the request is then held at the CA, certdog keeps the key (encrypted) until the certificate is issued. The PKCS#12 (PFX) can then be downloaded from the certificate's page  

How long it is available for is determined by the **Private Key Retention Period** in [Settings](settings.html), starting from when the certificate is issued  

If the *Private Key Retention Period* is 0, certdog does not keep private keys. A key can then only be downloaded with a certificate that is issued immediately, which is not possible when the request is held at the CA. In this case the user is told when making the request that a certificate issued for it will have no private key  

If you allow DN requests for an issuer whose CA requires manager approval, set the *Private Key Retention Period* to more than 0. The issuer form displays a warning under *Allow DN Requests* when it is 0:

<img src=".\images\adcs-key-retention-warning.png" alt="Private Key Retention warning" style="zoom: 50%;" />

Requests made by providing a CSR are not affected, as the user holds the private key  

**ACME, SCEP and EST**

A request made via ACME, SCEP or EST that is held at the CA is recorded and followed in the same way, and the certificate is added to certdog once it has been issued. However the client making the request is told that the certificate was not issued. For issuers used by these protocols, either use templates that do not require CA manager approval or switch **Approve Pending Requests** on  
