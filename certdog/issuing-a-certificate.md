---
layout: default
title: Issuing a Certificate
parent: Using Certdog
grand_parent: Certdog
---

# Issuing a Certificate

### From the UI

> This section describes certdog 2.0 and later. Earlier versions had separate **CSR Request** and **DN Request** menu items

From the menu, select **Request**. One page handles both kinds of request. Use the switch at the top right to choose:

* **From CSR** - if you have already generated a certificate signing request (CSR)
* **From DN** - if you want certdog to generate the key and request on your behalf. You download the certificate with its key (as a PKCS#12, JKS or PEM file) once it is issued

The switch only shows the choices your role allows. The issuer and team you have chosen are kept when you switch

You can also start a request from **My Issuers**: the **From CSR** and **From DN** buttons beside an issuer open this page with that issuer already chosen (see [My Issuers](certificate_issuers.html#my-issuers))

The form is in numbered parts. A summary of your request (**Your request**) is shown beside the form as you fill it in, with the full subject, the SANs, the issuer, the key and the team, and the **Request Certificate** button

---

**From CSR**

<img src="./images/request_from_csr.png" alt="Requesting a certificate from a CSR" style="zoom:50%;" />

1. **Your certificate signing request**. Drop a CSR file onto the page, click **Paste CSR** if you have copied it, or **Upload CSR** to choose a file. Once a valid CSR is read, its subject DN is shown. Click **Replace** to use a different CSR. If the CSR's DN is in reverse order, tick **Reverse the CSR's DN in the issued certificate** (where shown)
2. **Issuer and team**. Choose the issuer that will issue the certificate (each is shown with its type and when its CA expires), and the team the certificate will belong to
3. **Extra details** (optional). Click to open it, then enter any **Extra information** to keep with the certificate (e.g. "This certificate resides on server srv44772") and any email addresses to **Also notify**. These addresses are sent the certificate on issue and renewal reminders (if configured). Separate several addresses with commas, e.g. user1@org.com,user2@org.com

Click **Request Certificate**

---

**From DN**

<img src="./images/request_from_dn.png" alt="Requesting a certificate from a DN" style="zoom:50%;" />

1. **Subject**. Enter the **Common name (CN)** and any other fields (O, OU, C...). Tick **Also add it as a DNS name (SAN)** to add the CN as a DNS SAN, as TLS certificates need. Click **Type a DN instead** to type the whole DN, e.g. *CN=domain.com,O=organisation*
2. **Subject alternative names**. Choose the kind of name (e.g. DNS), enter it and add it. Each name added is shown as a chip, which can be removed
3. **Issuer, key and team**. Choose the issuer, the **CSR generator** (which sets the key type and size certdog generates) and the team
4. **Protect the key**. Enter a **Key password** of 8 characters or more. The generated key is kept under this password, and you need it to download the key once the certificate is issued
5. **Extra details** (optional). As for *From CSR* above

Click **Request Certificate**. The download format (PKCS#12, JKS or PEM) is no longer chosen before issue: choose it when you download

---

The certificate will be issued.

If the request needs approval first (by a [workflow](workflows.html#approvals), a Microsoft CA manager, or the upstream certdog of a [Certdog Issuer](create_certdog_issuer.html#requests-waiting-for-approval-upstream)), you are told that it is waiting and it is listed under **Approvals** > **My Requests** until it is issued. While it is waiting you can withdraw it from there (see [Withdrawing a Request](workflows.html#withdrawing-a-request))

Otherwise certdog opens the new certificate's [details page](viewing_certificates.html#the-certificate-details-page) straight away, with a banner saying it was issued:

<img src="./images/issuing_cert_issued.png" alt="The details page after issue" style="zoom:50%;" />

For a DN request, click **Download PKCS#12** in the banner to download the certificate with its private key there and then. Other formats (and the chain) are under **Download**

Note that the PKCS#12, JKS and PEM options will only work whilst the key data is retained. This period is defined in the [settings](settings.html) as the *Private Key Retention Period*

If this is set to 0 (zero), key data will not be retained, though you can still download the PKCS#12 file from the banner immediately following issuance

### From PowerShell

Obtain the certdog powershell module from the krestfield website or github. If unable to locate this, contact [support](mailto:support@krestfield.com)  

If you are running on windows and have installed certdog locally, the module will be able to detect the API URL. If not, create a file called  

``apiurl.conf``

And populate with the location of the API URL e.g.  

``https://127.0.0.1/certdog/api``

Save the file  

Open a PowerShell window  

Import the module:

```powershell
Import-Module .\certdog-module.psm1
```

If your API is not secured with a trusted TLS certificate, type:

```powershell
PS C:\temp> IgnoreSSLErrors
SSL Errors will now be ignored
```

**Login**

You can just type login and be prompted for your username and password (that will be hidden) or pass in one command:

```powershell
PS C:\temp> login -username admin -password password
Attempting login at: https://127.0.0.1/certdog/api
Authenticated OK
```

**Request a certificate** 

```powershell
PS C:\temp> Request-Cert -dn "CN=mydomain.com,O=My Org" -caName "Certdog TLS Issuer" -csrGeneratorName "RSA 2048 CSR Generator" -subjectAltNames @('DNS:www.mydomain.com','DNS:www.mydomain2.com') -teamName "Test Team" -p12Password password | Format-List


certId  : 6009da2a2c7b373bdc95bcbe
p12Data : MIIN7wIBAzCC....
```

### Using a shell script and cURL

Obtaining JSON data within shell scripts is messy. This example uses **jq** to carry out the parsing. On Mac machines, this can simply be installed by running the following:

```bash
brew install jq
```

On Ubuntu:

```
sudo apt install jq
```

Below is an example using cURL to login and request a certificate:

```bash
# First Login and Obtain the auth token
token=$(curl --header "Content-Type: application/json" --request POST --data '{"username":"admin","password":"password"}' --insecure https://127.0.0.1/certdog/api/login | jq -r '.token')

# Request a PKCS12
p12Data=$(curl --data '{ "caName":"Certdog TLS Issuer", "dn":"CN=testcert.com", "csrGeneratorName":"RSA 2048 CSR Generator", "p12Password":"password", "teamName":"Test Team" }' --header "Content-Type: application/json" --header "Authorization: Bearer $token" --request POST --insecure https://127.0.0.1/certdog/api/certs/request | jq -r '.p12Data')

echo $p12Data
```
