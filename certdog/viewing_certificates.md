---
layout: default
title: Viewing Certificates
parent: Using Certdog
grand_parent: Certdog
keywords: ["certificate list", "certificate details", "classic view", "columns", "chain"]
---

# Viewing Certificates

> This feature is available from certdog 2.0

From the menu choose **Certificates**

certdog has two certificate views:

* The **Standard view** - the default from certdog 2.0, described on this page. Saved searches and filters sit on the left, the certificates are shown in a table, and clicking a certificate opens a details pane on the right
* The **Classic view** - the view used by earlier versions of certdog. It is still available for those who prefer it (see [Switching to the Classic View](#switching-to-the-classic-view))

For details on finding certificates in either view, refer to [Searching Certificates](searching_certificates.html)

## The Certificates Page

<img src="./images/viewing_certs_list.png" alt="The Standard certificates view" style="zoom:67%;" />

* On the left are your **Saved searches** and the **Filters**. Click the filter button (to the left of the search box) to hide or show them
* At the top is the search box. Type the start of a certificate's name, a SAN, its serial number or thumbprint, and the list updates as you type
* Below the search box is the **Conditions** bar. Click **Add condition** to search on any field held for a certificate, such as key size or extended key usage (see [Searching Any Field with Conditions](searching_certificates.html#searching-any-field-with-conditions))
* Below the search box is the number of certificates found
* The table lists the certificates found. Click a certificate to open the [Details Pane](#the-details-pane)

<img src="./images/searching_certs_toolbar.png" alt="The toolbar" style="zoom:80%;" />

The buttons to the right of the search box are:

* **Compact** / **Comfortable** - show more or fewer rows on the screen
* **Columns** - choose which columns are shown (see [Choosing Columns](#choosing-columns))
* **Import** - import a certificate (only shown if your role allows this)
* **Classic view** - switch to the Classic view

### Status

The **Status** column shows whether the certificate is **Active**, **Expired**, **Revoked** or **Renewed**. An active certificate that expires within 30 days is shown as **Expiring** (in orange). From certdog 2.0 the number of days can be changed by an administrator with *Mark Certificates as Expiring* in [Settings](settings.html)

The **Expires** column shows the expiry date and how many days are left

### Sorting

Click a column heading to sort by that column. Click it again to reverse the order, and a third time to go back to the default order (the newest certificates first)

Not all columns can be sorted (for example, **SANs** and **Status**)

### Resizing Columns

Drag the edge of a column heading to make that column wider or narrower. Double click the edge to return the column to its starting width. If the columns are wider than the screen, scroll the table left and right

### Choosing Columns

Click **Columns** to choose which columns are shown

<img src="./images/viewing_certs_columns.png" alt="Choosing columns" style="zoom:80%;" />

Tick a column to show it and untick it to hide it. Use the arrows to move a column left (up) or right (down)

The columns available are: Common name, SANs, Issuer, Expires, Status, Owner, Team, Issued, Serial number, Key, Signature, Template, Monitored, Subject DN and Thumbprint. The **Common name** column is always shown

Click **Reset columns and widths** to return to the default columns

### Paging

Below the table, choose how many certificates are shown on each page (**Rows per page**) and move between pages

<img src="./images/viewing_certs_pager.png" alt="Paging" style="zoom:80%;" />

When more than 10,000 certificates match, certdog stops counting and shows **More than 10,000 certificates**. Refine the search to get an exact count

### Your Settings Are Saved

The columns you choose, their widths, the sort order, the number of rows per page, compact or comfortable, and whether the saved searches and filters are shown are all saved to your profile. They are used whenever you log in, from any browser

## The Details Pane

Click a certificate in the table to open the details pane. Click the certificate again, or click the **X**, to close it

<img src="./images/viewing_certs_pane.png" alt="The details pane" style="zoom:67%;" />

Use the up and down arrows at the top of the pane (or the **Up** and **Down** arrow keys) to move to the previous or next certificate in the list, without closing the pane

The pane has four tabs:

* **Overview** - how long is left before the certificate expires, its subject, issuer, serial number, dates, owner, team, SANs, key and thumbprint, and any extra information
* **Extensions** - the certificate's extensions, such as Key Usage, Basic Constraints, the CRL Distribution Points and the Authority Information Access
* **Chain** - the certificate's chain, up to the root CA (see below)
* **History** - what has happened to the certificate, with the most recent first. For example, when it was issued or imported, downloaded, when reminder emails were sent and when the owner or team was changed

<img src="./images/viewing_certs_pane_history.png" alt="The History tab" style="zoom:80%;" />

Values such as the subject, issuer, serial number, thumbprint and SANs can be copied to the clipboard by clicking them

At the bottom of the pane, click **Certificate** to download the certificate, or **Chain** to download the certificate chain (as a .p7b). Click **Full details** to open the [Certificate Details Page](#the-certificate-details-page)

### The Chain

The **Chain** tab shows the CA certificates that issued the certificate, up to the root CA

<img src="./images/viewing_certs_pane_chain.png" alt="The Chain tab" style="zoom:80%;" />

The line at the top tells you whether the chain is complete. If a CA certificate is not held in certdog, the chain is shown as incomplete and the missing issuer is marked **Issuer not held**

Click a CA certificate to view it in the pane. Click **Back to...** at the top of the pane to return to the original certificate

## The Certificate Details Page

Click **Full details** in the details pane to open the certificate details page. This contains everything known about the certificate along with the actions that can be performed on it

<img src="./images/viewing_certs_details.png" alt="The certificate details page" style="zoom:67%;" />

The page uses the full width of the window. At the top is the certificate's name, its status and its issuer. Click the issuer's name to view the issuer's certificate

The bar below shows how much of the certificate's lifetime has passed and how many days are left

If the certificate has been revoked or renewed, this is shown under the bar. A renewed certificate includes a link to the replacement

After you request or renew a certificate, certdog opens its details page straight away. A banner says that it was issued and, for a DN request, offers **Download PKCS#12**: download the certificate with its private key there and then, as certdog may not keep the key (see *Private Key Retention Period* in [Settings](settings.html))

### Actions

* **Renew** - renew the certificate. See [Renewing a Certificate](renewing-a-certificate.html)
* **Download** - download the certificate, the issuer's certificate or the certificate chain. If certdog holds the private key, the certificate and key can also be downloaded as a PKCS#12, Java keystore or PEM file. If certdog holds the request, the request (CSR) can also be downloaded. The certificate (and request) can also be copied to the clipboard in PEM format

<img src="./images/viewing_certs_download.png" alt="The Download menu" style="zoom:80%;" />

* The **More actions** button (the three dots) - depending on your permissions:
  * **Monitor expiry** / **Stop monitoring expiry** - whether reminder emails are sent as the certificate nears expiry
  * **Change owner** - assign the certificate to another user
  * **Move to another team** - associate the certificate with another team
  * **Trust on my computer...** - for a CA certificate, global administrators only. Downloads a script that makes the computer you are using trust the CA. See [Trusting CA Certificates](trusting_ca_certificates.html)
  * **Revoke...** - revoke the certificate. Select the reason and confirm. If the issuer requires approval for revocation, the request is sent for approval
  * **Delete...** - remove the certificate from certdog. Note that this will not revoke the certificate. If CRL or OCSP is in use, revoke the certificate before deleting it

<img src="./images/viewing_certs_more.png" alt="The More actions menu" style="zoom:80%;" />

### Tabs

* **Overview** - the certificate's details, grouped into Identity, Ownership and monitoring, Key and signature, and Identifiers. Administrators can click the owner or team to view that user or team. Values that can be copied (including every *Key and signature* value) show a copy icon when you hover over them. Click to copy
* **Extensions**, **Chain** and **History** - as described in [The Details Pane](#the-details-pane). Each CRL distribution point and Authority Information Access URL can be copied by clicking it. Clicking a CA certificate in the chain opens its details page
* **Notes and alerts** - add notes about the certificate (for example, where it is installed or a change reference), and extra email addresses that are sent expiry and delivery notifications as well as the owner

<img src="./images/viewing_certs_notes.png" alt="Notes and alerts" style="zoom:67%;" />

## Switching to the Classic View

To use the Classic view, click **Classic view** at the top right of the Certificates page

To return to the Standard view, click **Try the new view** in the Classic view

<img src="./images/viewing_certs_classic.png" alt="The Classic view" style="zoom:67%;" />

The view you choose is saved to your profile, so it is used whenever you log in. The certificate details page also follows your choice: the Classic view shows the Classic certificate details

Saved searches are shared by both views

For the Classic view, refer to:

* [Searching Certificates](searching_certificates.html#searching-in-the-classic-view)
* [Revoking a Certificate](revoking_a_certificate.html)
* [Changing Certificate Details](changing_certificate_details.html)

> The Standard view requires the ``POST /certs/search/page`` permission. If a user's role does not include this (for example, a custom role created before 2.0), only the Classic view is available. See [Roles](roles.html)

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| **/** | Jump to the search box |
| **Up** / **Down** | Move to the previous or next certificate (when the details pane is open) |
| **Esc** | Close the details pane |
