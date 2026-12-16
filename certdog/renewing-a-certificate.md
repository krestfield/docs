---
layout: default
title: Renewing a Certificate
parent: Using Certdog
grand_parent: Certdog
---

# Renewing a Certificate

From the certificate's details page (from **Certificates** in the menu, click the certificate, then **Full details**), click **Renew**:

<img src="./images/cert_details_page.png" alt="The Renew button on the certificate details page" style="zoom:40%;" />

(Before version 2.0: from the *Certificate Details* view select **Actions** then click **Renew Now**)

Depending on how the certificate was originally generated, the **Renew a certificate** page opens with **From DN** or **From CSR** selected:

<img src="./images/renew_cert_page.png" alt="The Renew a certificate page" style="zoom:40%;" />

Available details will be pre-populated, and a summary of the request is shown on the right. For a DN request you must enter a **Key password** again  

To renew from a CSR instead, click **From CSR** at the top right (or **From DN** to change back)  

Click **Renew Certificate**

The new certificate's details page opens straight away. For a DN request, a banner offers the new certificate with its private key as a PKCS#12 file, protected by the password you entered. Download it now if the [private key retention period](settings.html) is 0, as certdog will not keep the key

<img src="./images/renew_cert_done.png" alt="The renewed certificate" style="zoom:40%;" />

The new certificate shows **Renews** in its *Ownership and monitoring* section. Click **The previous certificate** to open the certificate that was renewed. The certificate that was renewed shows **Renewed by**, with a link to **The replacement certificate**. The renewal is also recorded in the **History** tab
