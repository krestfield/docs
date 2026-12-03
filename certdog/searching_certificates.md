---
layout: default
title: Searching Certificates
parent: Using Certdog
grand_parent: Certdog
keywords: ["find certificate", "filter", "saved search", "classic view"]
---
# Searching Certificates

From certdog 1.18 there are two certificate views: the **Standard view** and the **Classic view**. Refer to [Viewing Certificates](viewing_certificates.html) for details on each view and how to switch between them

* [Searching in the Standard View](#searching-in-the-standard-view)
* [Searching in the Classic View](#searching-in-the-classic-view)

Saved searches are shared by both views

## Searching in the Standard View

> This feature is available from certdog 1.18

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

> When upgrading to 1.18, certdog prepares the existing certificates for the search box in the background when it first starts. Until this has finished, the search box may not find certificates stored before the upgrade (the filters are not affected). The log records when this has completed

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

### Saving Searches

To save the current search, click **Save** at the top of *Saved searches*, enter a name and click **Save**

<img src="./images/searching_certs_save.png" alt="Saving a search" style="zoom:80%;" />

To update a saved search, select it, change the filters and save it again with the same name

Click a saved search to use it. Click **All certificates** to show all certificates

When a saved search is selected, two buttons are shown next to it:

<img src="./images/searching_certs_saved.png" alt="Saved searches" style="zoom:80%;" />

* The star - makes this your default search. It will be used whenever you open Certificates. Your default search is shown with a star
* The bin - removes the saved search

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