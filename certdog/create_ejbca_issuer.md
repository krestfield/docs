---
layout: default
title: Create an EJBCA Issuer
parent: Certificate Issuers
grand_parent: Certdog
---

# Create an EJBCA Issuer

To configure certdog to be able to request certificates from EJBCA (Community or Enterprise), the following is required:

* certdog can call EJBCA through its **web service (SOAP)** or its **REST API**. Turn on the one you choose in EJBCA: from Admin Web, choose **System Configuration** then click the **Protocol Configuration** tab
  * **Web service**: *Web Service* must be *Enabled*
  * **REST API** (EJBCA 7.4 or later): *REST Certificate Management* must be *Enabled*. To use [certificate sync](#certificate-sync), *REST Certificate Management V2* must be *Enabled* too. With EJBCA Enterprise, also enable *REST End Entity Management V2* so certdog can list the end entity profiles
* A **client key store**
  * This holds the key and certificate of an EJBCA administrator, issued from a CA in EJBCA (usually the ManagementCA), with access to the RA administrative functions
  * This is the certificate that certdog uses to log in to EJBCA. It can be a PKCS#12 (.p12, .pfx) or a JKS file
* A certificate profile must be configured to allow *Subject DN Override by CSR* and *Allow Extension Override*. See [EJBCA - Sample TLS Certificate Profile](ejbca_sample_tls_profile.html) for more details
* An end-entity profile must be configured with no subject DN attributes and set to allow *User Generated* tokens. See [EJBCA - Sample End Entity Profile](ejbca_sample_end_entity_profile.html) for more details

#### Which interface to choose

| | Web service (SOAP) | REST API |
|---|---|---|
| EJBCA versions | All | 7.4 or later |
| Lists the end entity profiles, certificate profiles and CAs to choose from | Yes | Enterprise: yes. Community Edition: CAs only. The profile names are typed in |
| [Certificate sync](#certificate-sync) | No | Yes (needs *REST Certificate Management V2*) |

Both use the same settings and the same client key store, and the interface can be changed later by editing the issuer

### 1. Obtaining the Client Key Store

If you are already familiar with EJBCA and issuing certificates for administrator access, skip this section and just ensure that you obtain a password protected PKCS#12 or JKS file with a certificate that has RA Administration privileges

There are several ways in which this can be obtained e.g. via the Admin Web console, the RA (Registration Authority) console or the CLI (Command Line Interface). The following details the RA process  

Log on to the **RA console**

Click **Enroll** and select Make New Request

<img src=".\images\ejbca_ra_enroll1.png" alt="image-20210205153413676" style="zoom:80%;" />

The above shows some initial default settings, but there may be specific certificate and end-user profiles configured for this purpose (that limit available options)

For Key-pair generation, select **On server**  

Choose an **algorithm**. Note: With the default profiles, you have access to all algorithms, if unsure which to choose, consult with your security personnel, though **RSA 2048 bits** is a common choice

For the *Subject DN Attributes*, enter a common name e.g. **certdog** and scroll down

In the *Provide User Credentials* section, enter a **username** and for **Enrollment code** - just enter a password

<img src=".\images\ejbca_ra_usercreds.png" alt="image-20210205154913701" style="zoom:67%;" />

You can leave *Email* empty

Scroll down to the *Confirm request* section and click **Download PKCS#12** (or **Download JKS**)

Save this **file** and retain the **password** (Enrollment code) entered above - this is required for the certdog configuration  

### 2. Set Administrator Permissions

From the RA, select **Role Management** and click **Roles**. If you have already configured a role which only allows RA administrator access you may use this, otherwise, click **Create New Role**

For the Role name, enter a name for this role e.g. Certdog RA Administrators

For the *Certificate Authorities*, add those that you wish to issue certificates from certdog

<img src=".\images\ejbca_ra_roles_cas.png" alt="image-20210205155549640" style="zoom:67%;" />

Select *all End Entity* permissions

For *End Entity Profiles*, add those profiles that you want to be applied for certificates issued from certdog. See the [EJBCA - Sample End Entity Profile](ejbca_sample_end_entity_profile.html) for an example   

Click **Add**

<img src=".\images\ejbca_ra_roles.png" alt="image-20210205160154396" style="zoom:67%;" />

From the list, click **Members**

<img src=".\images\ejbca_ra_role_member.png" alt="image-20210205160559465" style="zoom:67%;" />

Just click **Add Role Member**

<img src=".\images\ejbca_ra_add_member.png" alt="image-20210205160701792" style="zoom:67%;" />

For CA, select **ManagementCA**, select **Match with Serial Number (recommended)** then paste in the **certificate serial number** in the *Match Value* and click **Add**. This is the serial number of the certificate created in [step 1](#1-obtaining-the-client-key-store) above

Note: You can obtain this serial number by choosing **Search** in the RA, then click **Certificates**  and type the certificate name (e.g. certdog). Copy the serial number and paste into the **Match Value** above

From the administrative console (/adminweb), under **System Functions**, select Administrator Roles

Locate the role (e.g. Certdog RA Administrators) and select **Access Rules**

For the *Role Template*, ensure it says **RA Administrators**, select it if not. Check CAs selected are as required and click **Save**

The RA Administrators template allows the role to view the CAs' certificates, which [certificate sync](#certificate-sync) needs. If you use a custom set of access rules instead, include viewing end entities and certificates for the CA and end entity profile the issuer uses

### 3. Certificate Profile

Whichever profiles you wish to use with certdog - you must **check** the **Allow Subject DN Override by CSR** and **Allow Extension Override** options. For details on how to configure a sample profile for TLS, see [EJBCA - Sample TLS Certificate Profile](ejbca_sample_tls_profile.html)

### 4. End Entity Profile

It is recommended that a new End Entity profile be created for certdog. Ensure that under the *Main certificate data* section, the **User Generated** option is selected in *Available Tokens*. This is because certdog will be generating the CSRs (or they will be provided)

For an example on setting up an end-entity profile, see [EJBCA - Sample End Entity Profile](ejbca_sample_end_entity_profile.html)

Leave **Allow merge DN for all interfaces** (and **Allow merge DN Web Services**) unticked. If either is ticked, requests may fail. See [Errors when requesting certificates](#errors-when-requesting-certificates)

## certdog Configuration

Before starting this, ensure you have the following:

* **EJBCA's address**, with the port EJBCA takes client certificates on, e.g. https://ejbca.org.local:8443
  * Only the address is needed: certdog adds the path of the web service (/ejbca/ejbcaws/ejbcaws) or the REST API (/ejbca/ejbca-rest-api)
* The **client key store** and its password
  * As created in step 1 above
* The **name of the end entity** certdog requests certificates as, e.g. certdog. EJBCA creates it on the first request if it does not already exist
* If certdog does not already trust EJBCA's TLS certificate, the certificate of the CA that issued it (often EJBCA's **ManagementCA**)
  * This can be downloaded from the **RA Web**: select **CA Certificates and CRLs** from the top menu, then download the CA's certificate as **PEM**

The end entity profile, certificate profile and issuing CA can be chosen from lists once certdog has connected to EJBCA

### Set the Credential

First, store the client key store's password as a credential. Credentials are password stores that are referenced by a name

From the certdog menu, select **Credentials** and select **Add New Credential**

<img src="./images/ejbca_cred.png" alt="Adding a Password credential for the client key store" style="zoom:50%;" />

For *Credential Type*, select **Password**

Choose a name then enter the password. This is the password you set in step 1 above when enrolling for the certificate

Click **Add**

### Configure the EJBCA Issuer

From the certdog menu, select **Issuers & CAs** > **Certificate Issuers** and select **Add New Issuer**

Choose the **Keyfactor EJBCA** card and click **Next**

<img src="./images/ejbca_issuer_type.png" alt="Choosing the Keyfactor EJBCA card" style="zoom:50%;" />

Enter the details as follows:

* **Name**: This is the name you will refer to this issuer by. It has nothing to do with what has been configured in EJBCA and can be a name of your choice
* **Interface**: **Web service (SOAP)** or **REST API**. See [Which interface to choose](#which-interface-to-choose)
* **EJBCA address**: EJBCA's address and port, e.g. https://ejbca.org.local:8443
* **Client key store**: Browse to the client key store created in step 1
* **Client key store password**: Select the credential created in the *Set the Credential* section above
* **Trusted certificates**: Only required if certdog does not already trust EJBCA's TLS certificate. Add the certificate of the CA that issued it, in one of three ways:
  * **Paste PEM**: paste the certificate (or several), PEM encoded
  * **Upload file**: browse to a PEM or DER certificate file
  * **From certdog**: choose a CA certificate certdog already holds
* **End entity username**: The EJBCA end entity certdog requests every certificate as, e.g. certdog

<img src="./images/ejbca_issuer_connection.png" alt="The connection settings of an EJBCA issuer, using the REST API" style="zoom:50%;" />

To add a trusted certificate, click **Add certificates**, choose how to add it, then click **Add** and **Done**. The example below pastes the ManagementCA certificate:

<img src="./images/ejbca_issuer_trusted_paste.png" alt="Pasting the ManagementCA certificate into Trusted certificates" style="zoom:50%;" />

Click **Test Connection**. certdog opens the client key store, connects to EJBCA, and checks it is accepted as an EJBCA administrator. Each check is listed, with a warning or error saying what to change if one fails

<img src="./images/ejbca_issuer_test_connection.png" alt="The first Test Connection: the connection works and the lists are filled in" style="zoom:50%;" />

If a check fails, the box is red and says what to change. Here, certdog does not trust EJBCA's TLS certificate, because no trusted certificate was added (see [certdog does not trust the TLS certificate](#certdog-does-not-trust-the-tls-certificate)):

<img src="./images/ejbca_issuer_test_untrusted.png" alt="Test Connection failing because the TLS certificate is not trusted" style="zoom:50%;" />

Then choose:

* **End entity profile**: The name of the end entity profile. See step 4 above
* **Certificate profile**: The name of the certificate profile. Only those the end entity profile allows are listed. See step 3 above
* **Issuing CA**: The EJBCA CA that issues the certificates. Only those the end entity profile allows are listed

Click **Get List** beside a setting to fetch its list again (for example after changing a profile in EJBCA)

With the REST API of EJBCA Community Edition, the end entity and certificate profiles cannot be listed: type their names as they are in EJBCA. The test then warns that EJBCA checks the end entity profile when the first certificate is requested

Click **Test Connection** again to check the profiles and CA together: that the end entity profile allows the certificate profile and CA, and that the CA's certificate can be read

<img src="./images/ejbca_issuer_profiles_tested.png" alt="The second Test Connection, checking the profiles and issuing CA" style="zoom:50%;" />

Then complete the remaining settings:

* **Allow DN Requests** and **DN Restriction**: If you wish to restrict the DNs from certdog (this can also be done from EJBCA), select the *DN Restriction* here
* **Sync Certificates**: Optional. See [Certificate Sync](#certificate-sync)
* **Authorise Teams**: Add the Team(s) whose members will have access to this issuer. Type part of a team's name to search, then click it to add it (click the **x** to remove one), or tick **Select All**
* **Permitted CSR Generators**: Add the CSR Generators that may be used with this issuer for DN requests, in the same way

<img src="./images/ejbca_issuer_teams.png" alt="Authorising teams for the issuer" style="zoom:50%;" />

Click **Add**. certdog reads the issuing CA's certificate chain from EJBCA, and saves the issuer. It is then listed under **Issuers & CAs** > **Certificate Issuers**, with its issuing CA, interface and address

<img src="./images/ejbca_issuer_list.png" alt="The new EJBCA issuer in the list of certificate issuers" style="zoom:50%;" />

### Issuers created before version 2.0

An EJBCA issuer created with an earlier version keeps working, using the web service. When certdog starts, the certificates in an issuer's *Trust KeyStore* are moved into its **Trusted certificates**, and the Trust KeyStore is removed from the issuer. Its credential stays on the Credentials page, and can be deleted once nothing else uses it

The issuer's *Web Services URL* becomes its **EJBCA address**. To use the REST API, edit the issuer and change the **Interface**

## Certificate Sync

certdog can keep a copy of the certificates the issuing CA has issued, including those requested outside certdog, so they can be found and their expiry tracked in certdog. Private keys are never read

Sync needs the **REST API** interface, with **REST Certificate Management V2** enabled in EJBCA (System Configuration > Protocol Configuration). With the web service interface, the **Sync Certificates** switch cannot be turned on, and the form says the Interface must be set to REST API

To switch it on, edit the issuer and turn on **Sync Certificates**, then set:

| Setting | Description |
| ------- | ----------- |
| **Sync Every** | How often certdog asks EJBCA for certificates |
| **Team** | The team the imported certificates are added to. Required |
| **Owner** | The user who will own the imported certificates. Must be a member of the team. Required |
| **Include** | Issued certificates are always imported. Tick **Revoked** to also import certificates that have already been revoked, and **Expired** to also import certificates that have already expired |
| **Issued After** | Optional. Only certificates issued after this date are imported |
| **Extra Info** | Optional. Text added to each imported certificate's extra information. ``{serialNumber}`` and ``{caName}`` are replaced for each certificate |
| **Extra Emails** | Optional. Email addresses, separated by commas, that are also sent notifications (such as expiry reminders) for the imported certificates |
| **Track Expiry** | When on, certdog sends its [expiry reminders](certificate_expiry_reminders.html) for the imported certificates |

<img src="./images/ejbca_issuer_sync.png" alt="The Sync Certificates settings of an EJBCA issuer" style="zoom:50%;" />

With sync on, **Test Connection** also checks that EJBCA's certificate search can be used, and warns if not (for example, if REST Certificate Management V2 is turned off)

On each sync, certdog searches EJBCA for the issuing CA's certificates, 500 at a time, and imports those it does not already hold. Certificates EJBCA has revoked are marked revoked in certdog. The first sync catches up in the background

To see how the sync is going, click **View Sync Status** in the *Sync Certificates* section. From there, **Sync Now** runs a sync straight away, and **Re-sync...** reads all the CA's certificates again, for example after changing **Include** or **Issued After** (which otherwise only apply to certificates issued from then on). See [Synchronising Certificates from AD CS](adcs_certificate_sync.html) for more on the status page, notifications and permissions, which work in the same way

<img src="./images/ejbca_issuer_sync_status.png" alt="The sync status of an EJBCA issuer" style="zoom:50%;" />

## Errors when setting up the issuer

**Test Connection** and **Add** say what failed and what to check. The most common are below

### certdog does not trust the TLS certificate

```
certdog does not trust the TLS certificate of the EJBCA server at https://ejbca.example.com:8443/ejbca/ejbcaws/ejbcaws ... PKIX path building failed ...
```

The CA to trust is the one that issued the EJBCA **server's TLS certificate** (often EJBCA's **ManagementCA**), which is not usually the CA that will issue certificates (e.g. *IssuingCA01*). To see which CA it is, run this from the certdog server:

```bash
openssl s_client -connect ejbca.example.com:8443 -showcerts
```

Add that CA to the issuer's **Trusted certificates**, as above. Alternatively, add it to certdog's own trust store with ``manage-certs trust add`` (see [Managing Certdog's Own Certificates](manage_certificates.html#trusting-a-ca)), which certdog uses for EJBCA as well as the issuer's trusted certificates

### EJBCA did not accept the client certificate

```
EJBCA at ejbca.example.com:8443 did not accept certdog's client certificate ...
```

or

```
EJBCA at ejbca.example.com:8443 closed the connection while setting up TLS ...
```

Check that the client key store holds the certificate of an EJBCA administrator, issued by a CA in EJBCA (often ManagementCA), and that it has not expired or been revoked. Check also that the EJBCA address uses the port EJBCA takes client certificates on (usually 8443)

If the client key store cannot be opened at all, the password in its credential is most likely wrong. Correct the credential and test again

### Not allowed

```
EJBCA says certdog is not allowed to do this ...
```

The client certificate was accepted, but does not belong to an administrator role with the access needed. Go back to EJBCA and check the role's members and access rules (see step 2 above): it needs RA access to the end entity profile, certificate profile and CA the issuer uses

### Web service or REST API not found, or refused

```
EJBCA's web service was not found at ...
EJBCA's REST API was not found at ...
EJBCA's REST API refused the call (HTTP 403). Check that REST Certificate Management is turned on in EJBCA ...
```

Check EJBCA's address, and that the interface the issuer uses is enabled in **System Configuration > Protocol Configuration** (see [the requirements](#create-an-ejbca-issuer) above). The message names the protocol to enable: *Web Service*, *REST Certificate Management*, *REST Certificate Management V2* (certificate sync) or *REST End Entity Management V2* (listing profiles, Enterprise only). The REST API needs EJBCA 7.4 or later

Only enter EJBCA's address (e.g. https://ejbca.example.com:8443): certdog adds the path itself

### End entity profile not listed with the REST API

```
EJBCA's REST API cannot list the end entity profiles: that needs EJBCA Enterprise ...
```

This is a warning, not an error. EJBCA Community Edition's REST API cannot list end entity profiles, so type the names of the end entity and certificate profiles as they are in EJBCA. EJBCA checks them when the first certificate is requested. To have them listed, use the web service interface instead

## Errors when requesting certificates

### Wrong number of DNSNAME fields

If a certificate request fails with:

```
There was an error generating the certificate. org.ejbca.core.model.ra.raadmin.EndEntityProfileValidationException: Wrong number of DNSNAME fields in Subject Alternative Name.
```

check whether **Allow merge DN for all interfaces** is ticked in the End Entity Profile. If it is, untick it and click **Save**, then request the certificate again.

certdog uses the same EJBCA end entity for every request. With merge on, EJBCA adds the DNS name(s) saved on that end entity from an earlier request to the ones in the new request (for example the DNS name copied from the Common Name when **Use entity CN field** is ticked). The request then has more DNS names than the profile allows, even when the CSR has none. The same applies to **Allow merge DN Web Services**, if it is shown
