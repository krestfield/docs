---
layout: default
title: Changing Certificate Details
parent: Using Certdog
grand_parent: Certdog
---

# Changing Certificate Details

Although a certificate cannot be altered. The information that Certdog associates with a certificate can be altered, including:

* The owner
  * This is the user who owns the certificate

* The team
  * The certificate will be associated with this team. This may mean that other team members may be able to view and manage this certificate (if configured in the Settings)
* Extra information
  * Any extra information that a user wishes to assign to the certificate

* Additional emails
  * Email addresses, in addition to the owners, whom will also be sent reminder emails

* Expiry Monitoring
  * Whether to prevent emails being sent when this certificate nears expiry (if configured)
* Deletion
  * If the certificate is no longer required or created in error it may be deleted
  * Note that this will not revoke the certificate! It will only remove it from the local store. If CRL or OCSP is in use, revoke the certificate BEFORE deleting

These options are available from the certificate's details page. From **Certificates** in the menu, click a certificate, then click **Full details** in the panel that opens (before version 2.0: click a **Certificate** then choose **More**)

<img src="./images/cert_details_page.png" alt="The certificate details page" style="zoom:40%;" />

The **Ownership and monitoring** section shows the current owner, team and whether expiry is monitored

### Owner, Team and Expiry Monitoring

Click the **...** (more actions) button at the top right to view the available options:

<img src="./images/cert_details_more_menu.png" alt="The more actions menu" style="zoom:50%;" />

* **Stop monitoring expiry** (or **Monitor expiry**). Whether reminder emails are sent as this certificate nears expiry
* **Change owner**. Choose the new owner
* **Move to another team**. Choose the new team
* **Revoke...** See [Revoking a Certificate](revoking_a_certificate.html)
* **Delete...** Removes the certificate from certdog. This does not revoke it

If **Change owner** or **Move to another team** are selected you may select the new value from a drop down, then click **Save**:

<img src="./images/cert_details_change_owner.png" alt="Change owner" style="zoom:50%;" />

Note that, if not an admin, you are restricted to selecting your team membership and only assigning to users in those teams 

### Notes and Extra Notification Emails

To update the *Extra Information* (shown as **Notes**) or *Additional Emails* (shown as **Extra notification emails**), click the **Notes and alerts** tab. Make the changes, then click **Save notes** or **Save emails**

<img src="./images/cert_details_notes.png" alt="Notes and alerts" style="zoom:40%;" />

Remember to separate additional emails with commas. E.g. user1@krestfield.com,user2@krestfield.com
