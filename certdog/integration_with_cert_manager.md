---
layout: default
title: Integration with cert-manager
parent: Containers & Kubernetes
nav_order: 70
grand_parent: Certdog
keywords: ["cert-manager", "ClusterIssuer", "k8s"]
---

# Integration with cert-manager

> From version: 1.17.0

[cert-manager](https://cert-manager.io/) is the standard way of issuing and renewing certificates for workloads running in Kubernetes. Certdog's [ACME server](acme.html) can be used as a cert-manager issuer, so that certificates for your cluster are issued from any of Certdog's connected issuers (Local CA, Microsoft ADCS, EJBCA, Vault etc.)

This works whether Certdog runs standalone (e.g. on Windows or in Docker) or within the same cluster as cert-manager

This guide covers:

* Configuring an ACME service in Certdog for cert-manager to use
* Creating a cert-manager ACME `Issuer` (or `ClusterIssuer`) that points to Certdog
* Requesting certificates from it
* Troubleshooting common problems

## How it works

cert-manager acts as the ACME client and Certdog acts as the ACME server:

1. cert-manager creates an ACME account on the Certdog ACME service (using an External Account Binding if the service requires one)
2. When a certificate is requested, cert-manager places an order and Certdog returns a challenge for each domain
3. cert-manager solves each challenge, either by serving a token over HTTP (**http-01**) or by creating a DNS TXT record (**dns-01**)
4. Certdog checks the challenge and, once it is satisfied, issues the certificate from the issuer configured on the ACME service
5. cert-manager stores the certificate and key in a Kubernetes Secret and renews it automatically before it expires

The issued certificates are visible in Certdog like any other certificate, owned by the team and user associated with the ACME service

## Prerequisites

Before starting this guide, you will need the following:

* A running Certdog instance with an enabled ACME service (see [ACME](acme.html))
* A running Kubernetes cluster with [cert-manager installed](https://cert-manager.io/docs/installation/)
* `kubectl`, to deploy the issuer and certificate resources
* Network access from the cluster to the ACME service's **Directory URL** over **HTTPS**. ACME clients, including cert-manager, will not talk to an ACME server over plain HTTP
* Network access from Certdog to the domains being validated: port 80 for http-01 challenges, or DNS lookups that can see the TXT records for dns-01 challenges

If you want to solve http-01 challenges with the Kubernetes Gateway API, cert-manager must be installed with Gateway API support enabled (for example, with the Helm value `config.gatewayAPI.enabled=true`, or `config.enableGatewayAPI=true` before cert-manager 1.21). See [Running on Kubernetes Locally](running_kubernetes_locally.html) for an example

## 1. Configure the ACME service in Certdog

From the menu, select **Interfaces** and then choose **ACME**. Create a new service or edit an existing one, as described in [ACME](acme.html#configuration)

Pay attention to the following settings when the service will be used by cert-manager:

* **Local Certificate Issuer**. The issuer that cert-manager certificates will be issued from
* **Allow http-01 Challenges** / **Allow dns-01 Challenges**. Enable the challenge type(s) your cert-manager solvers will use (see [Choosing a challenge solver](#3-choose-a-challenge-solver))
* **Block Validation to Private Addresses**. Leave this unchecked if the domains you are issuing for resolve to private IP addresses (e.g. internal services, `*.svc.cluster.local` style names exposed through an internal gateway). If it is checked, http-01 validation of those domains will fail
* **External Account Binding Required**. If checked, you will need to create an EAB key and give it to cert-manager (see [External Account Binding](#using-external-account-binding))

Make a note of the **Directory URL**. It will look similar to:

```
https://certdog.example.com/certdog/acme/alias1/directory
```

where `alias1` is the **Alias** you set on the service. You can check the URL is correct, and reachable, by opening it in a browser. A JSON document listing the service's endpoints should be returned

## 2. Create the cert-manager issuer

cert-manager has two kinds of issuer:

* An `Issuer` can only issue certificates in the namespace it is created in
* A `ClusterIssuer` can issue certificates in any namespace

The configuration is the same for both, only the `kind` changes. The example below creates an `Issuer`. Save it as `certdog-issuer.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: Issuer                  # or ClusterIssuer
metadata:
  name: certdog-acme-issuer
  namespace: default          # remove for a ClusterIssuer
spec:
  acme:
    # The Directory URL of the Certdog ACME service
    server: https://certdog.example.com/certdog/acme/alias1/directory
    # Only needed if Certdog's TLS certificate is not trusted by default (see below)
    caBundle: LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0t...
    # Where cert-manager stores the private key of the ACME account it creates
    privateKeySecretRef:
      name: certdog-acme-account-key
    # How challenges are solved (see step 3)
    solvers:
    - http01:
        gatewayHTTPRoute:
          parentRefs:
          - name: acme-gateway
            namespace: default
            kind: Gateway
```

The fields are:

* **server**. The **Directory URL** of the Certdog ACME service. This must be the full URL, including `https://`
* **caBundle**. If the certificate protecting Certdog's HTTPS endpoint was issued by a CA that is not publicly trusted (e.g. your own internal CA), cert-manager will not trust it and will fail to connect. Provide the CA certificate(s) that issued it, as a base64 encoded PEM bundle. Remove this field if Certdog's TLS certificate is already publicly trusted
* **privateKeySecretRef.name**. The name of the Secret cert-manager will create to hold the key of the ACME account it generates when it first connects. You do not need to create this Secret yourself
* **solvers**. How cert-manager proves it controls the domains being requested. See [Choose a challenge solver](#3-choose-a-challenge-solver)

To create the `caBundle` value from a PEM file containing the CA certificate(s), run:

```bash
base64 -w0 ca-bundle.pem
```

On Windows (PowerShell):

```powershell
[Convert]::ToBase64String([IO.File]::ReadAllBytes("ca-bundle.pem"))
```

> If Certdog's TLS certificate was issued from one of Certdog's own issuers, you can download that issuer's CA certificates from Certdog. From the menu, select **Issuers & CAs** then **Certificate Issuers**, click the issuer and choose **Download PEM** (see [Certificate Issuers](certificate_issuers.html))

Apply the issuer:

```bash
kubectl apply -f certdog-issuer.yaml
```

Then check that it is ready:

```bash
kubectl get issuer certdog-acme-issuer -n default
```

```
NAME                  READY   AGE
certdog-acme-issuer   True    20s
```

If **READY** is not `True`, run `kubectl describe issuer certdog-acme-issuer -n default` and see [Troubleshooting](#troubleshooting)

### Using External Account Binding

If the Certdog ACME service has **External Account Binding Required** checked, cert-manager must present an EAB key before Certdog will create an ACME account for it

First, create the EAB in Certdog (see [Creating an EAB](acme.html#creating-an-eab)) and note the **KID** and **EAB MAC Key**

Store the MAC key in a Secret, in the same namespace as the `Issuer` (or in the `cert-manager` namespace for a `ClusterIssuer`):

```bash
kubectl create secret generic certdog-eab-key -n default \
  --from-literal=secret=<EAB MAC Key>
```

Then add `externalAccountBinding` to the issuer:

```yaml
# ...
spec:
  acme:
    # ...
    externalAccountBinding:
      keyID: <KID>
      keySecretRef:
        name: certdog-eab-key
        key: secret
```

The certificates issued through this ACME account will be associated with the Certdog user the EAB key was created for

See the [cert-manager documentation](https://cert-manager.io/docs/configuration/acme/#external-account-bindings) for more details

## 3. Choose a challenge solver

Certdog will only issue a certificate for a domain once cert-manager proves it controls that domain. cert-manager does this by solving either http-01 or dns-01 challenges. The challenge type must also be allowed on the Certdog ACME service

### http-01

cert-manager temporarily serves a token at `http://<domain>/.well-known/acme-challenge/<token>` and Certdog fetches it. Certdog must be able to resolve the domain and reach it on port 80

With the Gateway API, cert-manager creates a temporary `HTTPRoute` on an existing gateway:

```yaml
# ...
spec:
  acme:
    # ...
    solvers:
    - http01:
        gatewayHTTPRoute:
          parentRefs:
          - name: acme-gateway
            namespace: default
            kind: Gateway
```

With an Ingress controller, cert-manager creates a temporary `Ingress` instead:

```yaml
# ...
spec:
  acme:
    # ...
    solvers:
    - http01:
        ingress:
          ingressClassName: nginx
```

See the [cert-manager HTTP01 documentation](https://cert-manager.io/docs/configuration/acme/http01/) for all the http-01 options

### dns-01

cert-manager creates a `_acme-challenge.<domain>` TXT record using your DNS provider's API, and Certdog looks it up. This is the only option for wildcard certificates, and is useful when Certdog cannot reach the domain over HTTP. The DNS servers Certdog uses must be able to see the record

See [cert-manager's DNS01 documentation](https://cert-manager.io/docs/configuration/acme/dns01/) for the supported DNS providers and their configuration

## 4. Request a certificate

Certificates are requested from the Certdog issuer in the same way as from any other cert-manager issuer

### With a Certificate resource

Create a `Certificate` that references the issuer. Save it as `my-app-cert.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: my-app-cert
  namespace: default
spec:
  # The Secret the certificate and private key will be stored in
  secretName: my-app-tls
  dnsNames:
  - my-app.example.com
  issuerRef:
    name: certdog-acme-issuer
    kind: Issuer              # or ClusterIssuer
    group: cert-manager.io
```

Apply it and check its status:

```bash
kubectl apply -f my-app-cert.yaml
kubectl get certificate my-app-cert -n default
```

```
NAME          READY   SECRET       AGE
my-app-cert   True    my-app-tls   45s
```

Once **READY** is `True`, the certificate and private key are in the `my-app-tls` Secret, and the certificate will be listed in Certdog. cert-manager will renew it automatically before it expires

### With a Gateway or Ingress annotation

cert-manager can also create the `Certificate` for you. Annotate a `Gateway` (or `Ingress`) with the issuer name and cert-manager will request a certificate for each HTTPS listener's hostname (or each host in the Ingress's `tls` section):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: my-app-gateway
  namespace: default
  annotations:
    cert-manager.io/issuer: certdog-acme-issuer
    # use cert-manager.io/cluster-issuer for a ClusterIssuer
spec:
  gatewayClassName: kgateway
  listeners:
  - name: https
    hostname: my-app.example.com
    port: 443
    protocol: HTTPS
    tls:
      mode: Terminate
      certificateRefs:
      - name: my-app-tls
```

## Issuing certificates from an internal Certdog instance

Using a Certdog instance running in the same cluster as cert-manager is no different from using an external Certdog instance

The ACME service must still be served over HTTPS, otherwise cert-manager will not be able to request certificates. You will need something to provide the HTTPS endpoint, such as a gateway or a proxy providing TLS termination. The Certdog Helm chart can generate the required routes for a gateway (see [Customising with Helm](customising_with_helm.html#enabling-gateway-support))

The certificate for that HTTPS endpoint cannot come from Certdog's own ACME service, as cert-manager needs to connect to the ACME service before it can issue anything. Use a separate issuer for it, such as the bootstrap CA issuer described in [Running on Kubernetes Locally](running_kubernetes_locally.html#5-deploy-a-bootstrap-issuer-for-the-gateway-optional), and provide that CA in the `caBundle` field of the Certdog ACME issuer

## Troubleshooting

cert-manager records its progress on a chain of resources: `Certificate` → `CertificateRequest` → `Order` → `Challenge`. When something fails, describe each in turn to find the error:

```bash
kubectl describe certificate my-app-cert -n default
kubectl get orders,challenges -n default
kubectl describe challenge <challenge name> -n default
```

The Certdog logs also record each ACME request and the result of each challenge validation (see [Logs](logs.html))

**The issuer is not ready, with a TLS or `x509: certificate signed by unknown authority` error**

cert-manager does not trust the certificate protecting Certdog's HTTPS endpoint. Add the issuing CA certificate(s) to the `caBundle` field, base64 encoded

**The issuer is not ready, with a connection or "no such host" error**

Check that the `server` URL is the full **Directory URL**, including `https://`, and that it can be reached from inside the cluster (not only from your own machine)

**The issuer is not ready, with an external account binding error**

The ACME service requires EAB. Check that the `externalAccountBinding` section is present, that the `keyID` matches the **KID**, that the Secret holds the **EAB MAC Key**, and that the user the key was created for exists in Certdog and is enabled

**The challenge stays pending or fails**

* Check that the challenge type (http-01 or dns-01) is allowed on the Certdog ACME service
* For http-01, check that the Certdog server can resolve the domain and reach `http://<domain>/.well-known/acme-challenge/` on port 80. If the domain resolves to a private address, **Block Validation to Private Addresses** must be unchecked on the ACME service
* For dns-01, check that the TXT record was created and that the DNS servers used by Certdog can see it

**The order fails with a `caa` error**

**Check CAA Records** is enabled on the ACME service and the domain has CAA records that do not authorise any of the service's **CAA Identities**. Add a matching CAA record or update the identities (see [ACME](acme.html#configuration))
