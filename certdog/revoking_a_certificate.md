---
layout: default
title: Revoking a Certificate
parent: Using Certdog
grand_parent: Certdog
---

# Revoking a Certificate

From the menu choose **Certificates**  

Locate the certificate you wish to revoke. Refer to [Searching Certificates](searching_certificates.html) for details on how to find a specific certificate  

Click on the certificate, then click **Full details** in the panel that opens

On the certificate's details page, click the **...** (more actions) button at the top right, then click **Revoke...**:

<img src="./images/cert_details_more_menu.png" alt="Revoke in the more actions menu" style="zoom:50%;" />

Choose the reason you are revoking this certificate and click **Revoke certificate**:

<img src="./images/revoke_cert_dialog.png" alt="Choose the revocation reason" style="zoom:50%;" />

The status of the certificate changes from **Active** to **Revoked**, and a banner shows when and why it was revoked. The **History** tab shows the new entry:

<img src="./images/revoke_cert_history.png" alt="The revoked certificate and its history" style="zoom:40%;" />

(Before version 2.0: within the certificate details view, click **More Details**, then **Click to show revocation options**, choose the *Revocation Reason* and click **Revoke This Certificate**, then **Revoke Now**)

If this is a certificate from an external CA (e.g. a Microsoft CA), the certificate will be revoked on that CA. CRLs from that CA should now include this certificate's serial number
