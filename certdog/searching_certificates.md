---
layout: default
title: Searching Certificates
parent: Using Certdog
grand_parent: Certdog
keywords: ["find certificate", "filter", "saved search", "classic view", "conditions", "query builder", "advanced search"]
---
# Searching Certificates

From certdog 2.0 there are two certificate views: the **Standard view** and the **Classic view**. Refer to [Viewing Certificates](viewing_certificates.html) for details on each view and how to switch between them

* [Searching in the Standard View](#searching-in-the-standard-view)
* [Searching Any Field with Conditions](#searching-any-field-with-conditions)
* [Searching in the Classic View](#searching-in-the-classic-view)

Saved searches are shared by both views. Conditions can only be used in the Standard view

## Searching in the Standard View

> This feature is available from certdog 2.0

In the Standard view, the search box is at the top and your saved searches and filters are on the left. The list updates as soon as you type in the search box or change a filter

### The Search Box

<img src="./images/searching_certs_search_box.png" alt="The search box" style="zoom:67%;" />

Type the start of any of the following:

* The common name - e.g. **portal** finds *portal.acme.com*
* A subject alternative name - e.g. **www.portal** finds a certificate with the SAN *DNS:www.portal.acme.com*. The type (e.g. *DNS:*) does not need to be entered, and for a wildcard name (e.g. *\*.acme.com*) the *\*.* does not need to be entered
* The serial number - this may be pasted with or without colons or spaces (e.g. **2d:f0:39** or **2df039**)
* The thumbprint

The search is not case sensitive. It matches the **start** of the value, so **acme** finds *acme.com* but not *portal.acme.com*. To find certificates where a value appears anywhere in the subject, use the **Subject contains** filter (see below)

Press **/** to jump to the search box. Click the **X** to clear it

The search box and the filters can be used together

> When upgrading to 2.0, certdog prepares the existing certificates for the search box in the background when it first starts. Until this has finished, the search box may not find certificates stored before the upgrade (the filters are not affected). The log records when this has completed

### Filters

<img src="./images/searching_certs_filters.png" alt="Filters" style="zoom:80%;" />

The following filters are available:

* **Status** - *Any status*, *Active*, *Expired (not renewed)*, *Revoked*, *Revoked, still valid* (revoked certificates that have not yet expired) or *Renewed*
* **Expiring in the next** - 7, 30 or 90 days. Click the selected option again to remove it
* **Issued in the last** - 7, 30 or 90 days
* **Issuer** - the issuers of the certificates held in certdog
* **Key algorithm** - e.g. RSA, EC or ML-DSA
* **Team** - only shown if there are teams whose certificates you can search
* **Owner** - the user who owns the certificate

Click **More filters** for the following:

* **Expiring between** - certificates expiring between two dates. Either date may be left empty
* **Issued between** - certificates issued between two dates
* **Subject contains** - certificates whose subject contains the value entered, e.g. *O=Acme*
* **Serial number contains**
* **Extra info contains** - searches the extra information (notes) added to certificates

As with the Classic view, the search is an **AND** of all filters set (not an **OR**)

The number next to **Filters** shows how many filters are set. Click **Clear all** to clear them

#### Examples

* Certificates expiring in the next 30 days and owned by *admin* (as shown above): click **30 days** under *Expiring in the next* and choose **admin** from *Owner*
* Certificates issued by the issuer **CN=Certdog Test CA,O=Krestfield** with a subject containing **CN=mydomain**: choose the issuer from *Issuer*, click **More filters** and enter *CN=mydomain* in *Subject contains*
* Certificates expiring in 2027: click **More filters** and set *Expiring between* to 1 Jan 2027 and 31 Dec 2027

### Searching Any Field with Conditions

> This feature is available from certdog 2.0

The filters cover the most common searches. To search on any other field held for a certificate, such as its key size, extended key usage, certificate policy, CRL distribution point or signature algorithm, add a **condition** in the *Conditions* bar above the table

Click **Add condition**. Choose the field, the operator and the value, then click **Add**:

<img src="./images/searching_certs_add_condition.png" alt="Adding a condition" style="zoom:50%;" />

Nothing is searched until the condition is added, so a half-made condition never changes the results

Each condition is shown in the bar as a token that reads as a sentence, e.g. *Extended key usage is equal to Code Signing AND Key size (bits) is less than 2048*:

<img src="./images/searching_certs_conditions.png" alt="Two conditions" style="zoom:50%;" />

* Click a token to change it, and its **x** to remove it
* With more than one condition, choose **Match All** (a certificate must meet every condition) or **Match Any** (at least one). Clicking the **AND** / **OR** between two tokens also switches between them
* Click **Clear conditions** to remove them all
* A search can have up to 25 conditions

Conditions are combined with the search box and the filters: a certificate must match all of those **and** the conditions. Conditions are kept in [saved searches](#saving-searches)

#### Fields

The fields are grouped as follows:

| Group | Fields |
| --- | --- |
| Subject and names | Common name, Subject DN, Subject alternative name |
| Issuer | Issuer DN, Authority key identifier, Authority information access, CRL distribution point |
| Key and algorithms | Key algorithm, Key size (bits), ECC curve, Signature algorithm, Hash algorithm |
| Usage and policy | Key usage, Extended key usage, Certificate policy, Template |
| Identifiers | Serial number, Thumbprint, Subject key identifier |
| Dates | Issued (valid from), Expires (valid to), Import date, Revocation date, Last changed |
| Status | Revocation reason, Revoked, Renewed, CA certificate, Root CA certificate, Private key held by certdog, Imported (not issued by certdog), Expiry tracked, Issued via |
| Ownership | Owner, Extra info, Extra email address |

For fields with only a few different values (such as Key algorithm, Extended key usage or Template), the values held in certdog are offered in a drop-down

**Issued via** is how a certificate came into certdog, chosen from a drop-down: *ACME*, *EST*, *SCEP*, *API token*, *Signed-in user (UI or script)*, *certdog itself*, *Synced from a CA* or *Imported*. It is recorded for certificates stored from version 2.0, so older certificates have none: *is not equal to* finds those as well. It has no index, so it checks every certificate (see [Slow Conditions](#slow-conditions)); with many certificates, add a filter such as an issuer to narrow it down

#### Operators

| Field type | Operators |
| --- | --- |
| Text (and lists such as SANs or EKUs) | *is equal to*, *includes*, *starts with*, *ends with*, *is not equal to*, *does not include* |
| Numbers (e.g. key size) | *is*, *is not*, *is less than*, *is at most*, *is more than*, *is at least* |
| Dates | *is before*, *is after*, *is in the next* (days), *was in the last* (days), *is set*, *is not set* |
| Yes or no | *is yes*, *is no* |

Text is matched ignoring case, and literally (a value is never treated as a regular expression). For a list such as the SANs or EKUs, *is equal to*, *includes*, *starts with* and *ends with* match if **any** entry does, and *is not equal to* and *does not include* match only if **no** entry does. A DN can be typed with or without spaces after the commas, a serial number or thumbprint with or without colons, and a SAN without its type (e.g. *DNS:*)

#### Slow Conditions

Some fields have no index for some kinds of match, so every certificate has to be checked. Such a condition is marked with a warning icon, and the pop-over says so when you add it:

<img src="./images/searching_certs_slow_condition.png" alt="A condition that checks every certificate" style="zoom:50%;" />

With a few thousand certificates this makes no difference. With a very large number (hundreds of thousands or more) such a search may take a few seconds. Where possible, pick a value from the drop-down or use a field with an index (for example, *is equal to* on Key algorithm, Extended key usage or Template, or any date or number condition on an indexed field)

### Saving Searches

To save the current search, click **Save** at the top of *Saved searches*, enter a name and click **Save**

<img src="./images/searching_certs_save.png" alt="Saving a search" style="zoom:80%;" />

A saved search keeps the search box text, the filters and the conditions. To update a saved search, select it, change the filters or conditions and save it again with the same name

Click a saved search to use it. Click **All certificates** to show all certificates

When a saved search is selected, two buttons are shown next to it:

<img src="./images/searching_certs_saved.png" alt="Saved searches" style="zoom:80%;" />

* The star - makes this your default search. It will be used whenever you open Certificates. Your default search is shown with a star
* The bin - removes the saved search

**All certificates** also has a star. Click it to make *All certificates* your default search again, which clears the default from your saved searches:

<img src="./images/searching_certs_default.png" alt="All certificates as the default" style="zoom:50%;" />

### Searches From the Dashboard

Clicking a tile on the Dashboard (e.g. certificates expiring soon) opens the Certificates page with that search. The text **Showing the search from your link** is displayed above the table. Click its **X** to show all certificates, or change any filter to start a new search

## Searching in the Classic View


The Classic view shows all certificates issued in the last day. You can perform some filtering and searching by using the header options:  

![image-20210122133824835](./images/search_headings.png)

For more advanced searches, click the Certificate Search bar:  

![image-20210122133945462](./images/search_bar.png)

Which will open the available search options:  

<img src=".\images\search_options.png" alt="image-20210319175222870" style="zoom:67%;" />

Select the options you wish to search on. The top items (those with a check box beside them) will only be  included in the search if the check box is ticked  

The other items will always be included in the search but if left empty (or set to **All**) will return all possibilities  

The resulting query is an **AND** of all items (not an **OR**). For example, if  you selected *expiring in the next 5 days* and *subject contains CN=test* the search would be for all certificates that are expiring in the next 5 days that have a subject with contains *CN=test*  

#### Examples

* Certificates expiring in the next 5 days:

<img src=".\images\expiring_next_5_days.png" alt="image-20210122134453299" style="zoom:67%;" />

​      Uncheck the Issued in the last option and check the Expiring in next option  

​      Choose 5 days from the drop down and click Search

* Certificates issued by the issuer **CN=Certdog Test CA,O=Krestfield** with a subject containing **CN=mydomain**

<img src=".\images\issuer_and_subject_filter.png" alt="image-20210122135124788" style="zoom:67%;" />

* Certificate Expiring in 2023

​      Uncheck all items and leave others at their default

​      Check **Expiring between** and set the dates as follows

![image-20210122135430648](./images/expiring_2023.png)

### Saving Searches in the Classic View

If there is a particular search that you wish to easily recall, once configured, enter a name for this search and click Save:

<img src=".\images\saving_searches1.png" alt="image-20210319175444785" style="zoom:67%;" />

You may then select this search from the drop down list to populate the details

<img src=".\images\saving_searches2.png" alt="image-20210319175550798" style="zoom:67%;" />

If you wish one of these searches to be the initial search whenever you click Certificates, click the **Set as Default** button. This will then use this search by default