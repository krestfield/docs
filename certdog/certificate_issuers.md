---
layout: default
title: Certificate Issuers
parent: Certdog
nav_order: 50
has_children: true
---

# Certificate Issuers

Certificate Issuers are a combination of 

* A Certificate Authority

* A Certificate Profile (called a Certificate Template in Microsoft AD CS) 

* And *optionally*, [DN Restrictions](dn_restrictions.html)

Certificate Issuers enable you to combine these items in order to make certificate issuance simpler and to control what types of certificates can be issued  

For example, you could create a Certificate Issuer that combines an Issuing CA with a TLS Profile (or template) with a DN Restriction set that only allows certain domain names. Then refer to this with a name - e.g. TLS Certificates  

The Certificate Authority may also be another certdog: a [Certdog Issuer](create_certdog_issuer.html) sends its requests to a Certificate Issuer on an upstream certdog, so that this certdog never connects to the CA itself. See [Using Certdog in RA Mode](certdog_ra_mode.html)  

Teams are given permissions on specific Certificate Issuers meaning you can also control who then has access to request these types of certificates  

When you request a certificate you then select the *Organisational TLS Certificates* issuer and certificates will be issued with the profile selected from the CA specified. The requested DN must also conform to the DN Restriction's rules

For more information on creating certificate issuers click one of the following links:

* [Create a Local Certificate Issuer](create_local_certificate_issuer.html#3-create-a-certificate-issuer)
* [Create a Microsoft AD CS Certificate Issuer](create_adcs_certificate_issuer.html#2-create-a-certificate-issuer) (for versions before 2.0, or the legacy ADCS Driver, see [here](create_adcs_certificate_issuer_legacy.html#2-create-a-certificate-issuer))
* [Create an EJBCA Certificate Issuer](create_ejbca_issuer.html#configure-the-ejbca-issuer)
* [Create an Upstream Certdog Issuer](create_certdog_issuer.html) (from version 2.0.0). Requests certificates from an issuer on another certdog, with this certdog acting as a Registration Authority. See [Using Certdog in RA Mode](certdog_ra_mode.html)
* [Create a HashiCorp Vault Issuer](create_vault_issuer.html) (from version 2.0.0). Requests certificates from a role in Vault's PKI secrets engine, and can sync the certificates Vault has issued
* [Create a Dogtag PKI Issuer](create_dogtag_issuer.html) (from version 2.0.0). Requests certificates from a Dogtag PKI (or Red Hat Certificate System) CA as a Dogtag agent, and can sync the certificates the CA has issued

## The Certificate Issuers Page

> This section describes certdog 2.0 and later

From the menu, select **Issuers & CAs** then **Certificate Issuers**

Each issuer is listed with:

* The icon of its type (Local CA, Microsoft CA, Certdog, EJBCA, HashiCorp Vault, Dogtag...) and its name
* Its **issuing CA**, and when that CA's certificate expires
* What it **connects to**: for example the ADCS agent, the address of an EJBCA, Vault or Dogtag server and the role or profile used
* The state of its **certificate sync**, for issuer types that can sync their CA's certificates (Microsoft CA, Certdog, EJBCA, HashiCorp Vault and Dogtag PKI)

<img src="./images/issuers_list.png" alt="The Certificate Issuers page" style="zoom:50%;" />

Type in the search box to find an issuer by name, or choose a type to list only issuers of that type. Click an issuer to see its details, its CA certificates and the actions for it (such as **View/Edit**, **Download PEM** and **Trust on my computer**, see [Trusting CA Certificates](trusting_ca_certificates.html))

### Adding an Issuer

Click **Add New Issuer**. Each type of issuer is shown as a card with a one-line summary and tags (such as *Sync* for types that can sync their CA's certificates, or *Templates* for Microsoft CAs), in two groups:

* **Run by certdog**: a *Local (Internal) CA*
* **Connect to an existing CA**: *Microsoft CA*, *Certdog Issuer*, *Keyfactor EJBCA*, *HashiCorp Vault* and *Dogtag PKI*

<img src="./images/issuer_type_cards.png" alt="Choosing the type of issuer" style="zoom:50%;" />

Click a card, then **Next**, to open the form for that type (or double click the card). The pages linked above describe each form

## My Issuers

Users see the issuers they may request from under **My Issuers** in the menu. Each issuer shows its type's icon, its issuing CA and when that CA expires, with **From CSR** and **From DN** buttons (**From DN** only where the issuer allows DN requests) that open the [Request](issuing-a-certificate.html) page with the issuer already chosen. Type in the search box to find an issuer

<img src="./images/my_issuers.png" alt="My Issuers" style="zoom:50%;" />
