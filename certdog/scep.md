---
layout: default
title: SCEP
parent: Protocols
grand_parent: Certdog
keywords: ["Intune", "MDM", "NDES", "mobile device enrolment", "enrollment"]
---

# SCEP

> This feature is available from certdog 1.16

Certdog supports the SCEP protocol ([RFC8894](https://datatracker.ietf.org/doc/html/rfc8894)) 

Multiple SCEP end points can be created - each with a different configuration. This allows for multiple setups that may provide different certificate types from different CAs.

Only RSA issuers are supported currently.

## Configuration

From the menu, select **Interfaces** and then choose **SCEP**

Click **Add New SCEP Service**. From version 2.0 the form is in titled sections. The recommended settings are already chosen, and settings that depend on another are indented and only shown when they apply

<img src="./images/scep_new_service_1.png" alt="New SCEP service: Service, Certificates and RA Certificate" style="zoom:50%;" />

#### Service

* **Service Name**. A name to identify the service to administrators. End users will not see this value
* **Enabled**. When disabled, the service refuses all requests
* **Alias**. The name of this service in the SCEP URL, which makes the URL unique. Letters and numbers only
* **Base URL**. The address where the SCEP service is hosted. This is pre-populated from the [System URL](settings.html). If clients reach the service through another DNS name or a load-balancer, update it here. Click **Use system URL** to go back to the System URL
* **SCEP URL**. Worked out from the Base URL and Alias. Give this URL to devices (e.g. as the SCEP server in an MDM profile). Click it to copy it

#### Certificates

* **Certificate Issuer**. The issuer that certificates requested from this service are issued from
* **Additional Certificate Information**. Optional. Recorded in certdog against each certificate this service issues
* **Next CA Certificate**. Optional. The certificate of the CA that will replace the current one. Devices that ask for it (GetNextCACert) can then trust the new CA before the changeover

#### RA Certificate

* **RA Issuer**. The certificate issuer that issues the RA certificate
* **Allow a Different CA**. The certificate issuer and the RA issuer must normally be backed by the same CA. Turn this on to skip that check
* **RA CSR Generator**. The CSR generator used to create the RA certificate's key and CSR
* **RA DN**. The subject name of the RA certificate
* **Renew Automatically**. Have certdog renew the RA certificate. **Renew At (%)** sets the percentage of its life remaining at which it is renewed
* **Renew Now** (when editing). Issue a new RA certificate when you update

#### How Devices Are Authorised

<img src="./images/scep_new_service_2.png" alt="New SCEP service: How Devices Are Authorised and Device Compatibility" style="zoom:50%;" />

* **Use Global Shared Secret**. Accept one shared secret, set here (**Global Shared Secret**), as the challenge password for every device
* **Use Long Life Shared Secrets**. Allow a secret to be used again by the device that first used it. When off, each secret can be used once
* **Microsoft Intune Validation**. From version 2.0. Use this SCEP service as the third-party CA for Intune SCEP profiles: challenge passwords are validated by Intune, and Intune is told of each certificate issued or failure. See [Microsoft Intune](#microsoft-intune) below
* **Allow Authorisation by Certificate**. Allow a device to authorise a request by signing it with a certificate it already holds, as devices do to renew. When on:
  * **Issue to Trusted Certificates**. Issue to a request signed with a certificate trusted by certdog (see [Trusted Certificates](#trusted-certificates)), without a shared secret
  * **Issue to Past Certificates**. Issue to a request signed with a certificate this service issued before. Most devices renew this way, with a new enrolment request signed by the current certificate
* **Allow Unauthorised Requests**. Accept requests that are not authorised. They are held for approval in certdog and the device polls for the result. When on:
  * **Create Approval Workflow**. Create the workflow that catches unauthorised requests (see [Handling Unauthorised Requests](#handling-unauthorised-requests))
  * **Max Poll Count**. How many times a device may ask for the result of a request that is waiting for approval. After this, it receives a failure response
  * **Min Poll Interval (seconds)**. The shortest time a device must wait between asking. A device that polls more often receives a failure response with the time left to wait

#### Device Compatibility

* **Require POST for PKI Operations**. Reject PKI operations (certificate requests) sent with GET. Leave this off unless every device uses POST: several clients, including Cisco IOS and certmonger, only use GET. From version 2.0, new services accept GET by default
* **Enforce Correct Content Type**. Reject requests that are not sent as ``application/x-pki-message``. Many devices send another content type, or none
* **Enforce Correct Key Usage**. Reject requests signed with a certificate that is not allowed to sign (without the *digitalSignature* key usage). Leave this off for clients such as sscep, which sign their first request with a self-signed certificate that has no key usage extension. From version 2.0, new services have this off by default
* **Respect Key Usage**. Encrypt the response to the device's certificate only if it allows key encipherment, otherwise encrypt with the challenge password
* **Enforce Matching Certificate and Request**. Require a self-signed certificate that signs a request to have the same subject name as the request
* **Return Issued Certificate Only**. From version 2.0. Return only the issued certificate, without the CA certificates. Needed by some clients, such as Jamf and Juniper devices
* **Cisco IOS Compatibility**. From version 2.0. Always accept GET for PKI operations and return only the issued certificate, as Cisco IOS and IOS-XE need. Older IOS versions also need the *Legacy* algorithms (below)

#### Algorithms

<img src="./images/scep_new_service_3.png" alt="New SCEP service: Algorithms and Certdog Connection" style="zoom:50%;" />

Only RSA is supported for signatures, so there is nothing to choose for the signature algorithm

* **Accepted Digest Algorithms**. The digests devices may sign their requests with. Type to search
* **Accepted Encryption Algorithms**. The ciphers devices may encrypt their requests with
* **Signing Digest**. The digest the service signs its responses with (with the RA certificate's key)
* **Encryption Algorithm**. Used to encrypt responses when the device's own choice cannot be used
* **Key Wrap Algorithm**. Used to wrap the encryption key when a response is protected with the challenge password

**SHA1** and **DES3** are listed as *(legacy)*. They are never chosen by default, and are never used for the service's own responses. Add them only for old devices that need them (for example, older Cisco IOS versions)

#### Certdog Connection

* **Certdog API URL**. The URL the SCEP service uses to call the certdog API (usually on the same server). If certdog is clustered this may be different to what is pre-populated, and should be updated
* **Create Team and User**. If on (the default), a new user and team are created, dedicated to this SCEP service. All certificates issued from the service belong to this user and team. The created team is given the built-in *SCEP Service* role. If off, enter the **Team ID** and **User ID** of an existing team and user: the team must have a role that permits the calls the SCEP service makes (e.g. the *SCEP Service* role). See [Service Roles](roles.html#service-roles)
* **Issue a New API Token** (when editing). Give the service's user a new API token

Click **Add**

### Editing a Service

To edit a service, click the service and choose **View/Edit**:

<img src="./images/scep_services_actions.png" alt="SCEP Services: a service selected, showing View/Edit, Delete, Manage Secrets and Manage Trusted Certs" style="zoom:50%;" />

The information previously entered will be displayed and can be edited. Note that if *Create Team and User* (*Auto Generate Credentials* before version 2.0) was previously set, the created *Team* and *User* IDs will now be displayed and can be viewed:

<img src="./images/scep_team_user_ids.png" alt="Editing a SCEP service: Team ID and User ID with View buttons" style="zoom:50%;" />

Click **Update** to save the new settings

### Disabling a Service

From the SCEP menu, select the service and choose **View/Edit**

Uncheck the **Enabled** button

If a client makes a request when the service is disabled all requests will be rejected

### Deleting a Service

From the SCEP menu, select the service and choose **Delete**

Click **Yes** to confirm

## Microsoft Intune

> This feature is available from certdog 2.0

A SCEP service can act as the third-party CA for Microsoft Intune SCEP certificate profiles. Intune creates a challenge password for each device; when the device sends its request, the SCEP service asks Intune to validate the challenge, and tells Intune of each certificate issued or each failure

**In Microsoft Entra ID**, register an application for certdog. Give it the Intune API permission **scep_challenge_provider** and the Microsoft Graph permission **Application.Read.All**, both as *application* permissions, and grant admin consent. Create a client secret for it

**In certdog**, edit the SCEP service and turn on **Microsoft Intune Validation**, then enter:

* **Intune Tenant**. The Entra ID tenant, e.g. *contoso.onmicrosoft.com* or the tenant ID
* **Intune App ID**. The application (client) ID of the app registration
* **Intune App Secret**. The client secret. It is encrypted when saved and is never shown again: when editing, leave it blank to keep the current secret
* **Advanced: endpoints for national clouds**. Only for national clouds (e.g. US Government): the Entra ID authority URL, the Microsoft Graph URL and the Intune resource URL. Leave empty for the public cloud

**In Intune**, create a SCEP certificate profile with the service's **SCEP URL** as the SCEP server, and a trusted certificate profile with the issuing CA's root certificate

## Handling Unauthorised Requests

When the **Allow Unauthorised Requests** setting is disabled, Certdog will deny any SCEP request without a valid token or a trusted certificate

You can optionally allow processing of unauthorised requests by toggling the **Allow Unauthorised Requests** setting, as described above. By default, this will allow all unauthorised requests, without any further checks or form of approval 

To add extra checks or require approval in Certdog, you can use [Workflows](workflows.html). When creating a SCEP server, you have the option of enabling **Auto Create Workflow** if unauthorised requests are allowed. This will create a workflow which matches the SCEP service's user, and requires all certificate requests to be approved by an admin

You can edit the auto-created workflow after the SCEP service is created, or you can create your own workflow instead. You may want to consider the following when using workflows with SCEP:

- The workflows will not update when the SCEP server is updated - if you change the user, the workflow may no longer match SCEP requests
- To prevent a certificate from being issued, you need to use a workflow action capable of interrupting the request. Currently, this includes **Obtain Approval** and **Run Script** with **Use As Approval** enabled
- The auto created workflow only matches against the user, so it is advised to use a separate user specifically for SCEP when you are using the default workflow
- If you want to be as specific as possible, you can match against the user, team, and issuer used by the SCEP server

When **Allow Unauthorised Requests** is enabled, pre-authorised requests (those using secrets or trusted certificates) indicate to Certdog that workflows which could interrupt this request should be bypassed. For added security, a user must be explicitly given the ability by checking the **Can Bypass Interruptible Workflows** option. The auto-created user for SCEP has this option enabled, but if you are using your own user, you must enable it yourself. If this is not enabled for the SCEP user, all pre-authorised requests will also go through the workflows, often preventing them from being issued or requiring approval for all of them

This does mean that you cannot run interruptible (obtain approval or script-as-approval) workflows on pre-authorised requests when **Allow Unauthorised Requests** is enabled. There may be alternative solutions depending on your use case. For example, if you can use two different aliases, you can split your SCEP server into two parts - one for authorised requests, and one for unauthorised requests

## Managing Secrets

Secrets are used to allow new clients to request certificates, and optionally can be required for renewing certificates too.
It is expected that these secrets are distributed out-of-band to client devices as needed.
Depending on configuration, these may be single-use or long-lived.

Note if **Use Global Shared Secret** is enabled, all secrets supplied will be tested against the configured global shared secret, and not against any of the other stored secrets.

### Adding a New Secret

Too add a secret, select the SCEP service:

<img src="./images/scep_services_actions.png" alt="SCEP Services: a service selected, showing View/Edit, Delete, Manage Secrets and Manage Trusted Certs" style="zoom:50%;" />

 and choose **Manage Secrets**:

<img src="./images/scep_secrets_new.png" alt="SCEP Secrets: a generated secret ready to add" style="zoom:50%;" />

Either enter a secret value, or click **Generate Random Secret** (generating a secret value on your behalf). Click the button to the right of the New Secret text box to copy the value

This value will not be displayed again and must be securely passed to the client

Once copied, click **Add Secret**

### Deleting Secrets

Select the SCEP service and choose **Manage Secrets**:

<img src="./images/scep_secrets_delete.png" alt="SCEP Secrets: a secret selected, showing Delete" style="zoom:50%;" />

Select the secret to delete and click **Delete**

## Trusted Certificates

Trusted certificates can be used to authorise client devices either in addition to or instead of a shared secret.
A client certificate is authorised if it matches a trusted certificate or it was issued by a trusted certificate.

This allows authorising clients which cannot use shared secrets without manually authorising requests.
Additionally, clients can be moved from an old issuer to a new issuer automatically, by trusting all certificates (clients) issued by the previous issuer.

Note because a trusted certificate can be used multiple times to request a new certificate, unlike when using single-use secrets, a malicious client can act as an issuer if marked as trusted.

### Add a Trusted Certificate

Select the SCEP service:

<img src="./images/scep_services_actions.png" alt="SCEP Services: a service selected, showing View/Edit, Delete, Manage Secrets and Manage Trusted Certs" style="zoom:50%;" />

 and choose **Manage Trusted Certs**:

<img src="./images/scep_trusted_certs_new.png" alt="SCEP Trusted Certificates: a certificate uploaded, ready to add" style="zoom:50%;" />

Click **Upload** and choose a PEM formatted certificate. Its subject is shown, and **Add Trusted Certificate** becomes available: click it to add the certificate

### Delete a Trusted Certificate

Select the SCEP service and choose **Manage Trusted Certs**:

<img src="./images/scep_trusted_certs_delete.png" alt="SCEP Trusted Certificates: a certificate selected, showing Delete" style="zoom:50%;" />

Select the certificate to be deleted and click **Delete**

## Letting a Department Manage Its Certificates

Certificates issued through a SCEP service belong to the service's team and are owned by the service's user, so by default only administrators can see and revoke them. To let the people the service was set up for (e.g. a department) find and revoke their devices' certificates themselves, in the console or with the REST API or PowerShell, without changing the global settings, see [Managing Certificates Issued Through EST, SCEP and ACME](managing_interface_certificates.html)

## Troubleshooting

Some common issue(s) are listed below to help if you are having problems with your SCEP server.

If none of these fix your issue, please contact support for help.

### Authorised Requests Still Require Approvals

You may notice requests being marked for approval or denied despite trusted certificates or shared secrets being accepted by the SCEP server.

This can happen if your SCEP user does not have the required permissions to bypass workflows, resulting in all requests (even authorised requests) getting stopped by the workflow which flags them for approval.

To fix this, select **Users** from the menu, select your user, click **View/Edit**, check **Can Bypass Interruptible Workflows**, and then click "Update".

Alternatively, from version 2.0, create a role with **Bypass Interruptible Workflows** set (see [Roles](roles.html#additional-permissions)) and add it to the SCEP user's team.

### Unauthorised Requests Do Not Require Approvals

When the **Allow Unauthorised Requests** option is enabled by itself, all requests will be accepted. You must rely on Workflows to capture unauthorised requests if you want to use approvals or run further checks.

When **Auto Create Workflow** is enabled, a Workflow is created which matches the SCEP user and requires approval from any admin.

If no such Workflow exists, or it is configured incorrectly, you can create one or update the current one to run on **Certificate Requested**, match your SCEP user, and use **Obtain Approval** as its action.
