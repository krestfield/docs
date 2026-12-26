---
layout: default
title: Deploying to Kubernetes
parent: Containers & Kubernetes
nav_order: 30
grand_parent: Certdog
keywords: ["k8s", "container", "helm install", "helm upgrade", "imagePullSecrets", "ImagePullBackOff", "EST", "TLSRoute", "re-enrolment", "426 Upgrade Required", "master password secret", "high availability", "load balancing", "replicas", "PKCS#11", "HSM", "ReadWriteMany", "CRL storage", "PodDisruptionBudget", "CreateContainerConfigError"]
---

# Deploying Certdog to Kubernetes

> From version: 1.17.0. This page describes version 2.0.0

This guide installs Certdog on a Kubernetes cluster you already have, using Certdog's Helm chart. To try Certdog on a
cluster on your own computer first, see [Running on Kubernetes Locally](running_kubernetes_locally.html).

* TOC
{:toc}

## What is installed

On Windows or Linux, Certdog runs as one application. On Kubernetes each part runs separately, so each can be given
its own resources or number of copies:

| Component | What it does | Address |
|---|---|---|
| **ui** | The web console | ``https://<host>/certdog/ui/`` |
| **api** | The REST API, which everything else uses | ``https://<host>/certdog/api`` |
| **acme** | ACME | ``https://<host>/certdog/acme`` |
| **est** | EST (from version 2.0.0) | ``https://<host>/.well-known/est`` |
| **ocsp** | The OCSP responder | ``http://<host>/certdog/ocsp`` |
| **scep** | SCEP | ``http://<host>/certdog/scep`` |
| **crl** | Publishes CRLs | ``http://<host>/certdog/crl`` |
| **db** | The MongoDB database, if Certdog manages it | Inside the cluster only |

A *gateway* receives requests from outside the cluster and passes each one to the right component.

## Before you start

You need:

* A Kubernetes cluster. Certdog has been tested with Kubernetes v1.34 and v1.35
* [``kubectl``](https://kubernetes.io/docs/tasks/tools/) and [``helm``](https://helm.sh/docs/intro/install/) on your computer
* From [Support](https://www.krestfield.com/support): the address of our image registry, and a username and password for it

Check that ``kubectl`` is using the right cluster. ``helm`` uses the same one:

```bash
kubectl config current-context
kubectl config get-contexts     # every cluster it knows
```

Everything below goes in one namespace, here called ``certdog``:

```bash
kubectl create namespace certdog
```

## 1. Give the cluster access to the Certdog images

Store the registry's username and password in the cluster, so that it can download the images:

```bash
kubectl create secret docker-registry certdog-registry --namespace certdog \
  --docker-server=<registry address> \
  --docker-username=<username> \
  --docker-password=<password>
```

Then sign ``helm`` in, so that it can download the chart. It asks for the password:

```bash
helm registry login <registry address> --username <username>
```

## 2. Choose the database

Certdog stores everything in a MongoDB database. Either Certdog runs one in the cluster (*managed*), or you provide
your own (*external*).

### Managed

This is the default. The database is run by MongoDB's own operator, which must be installed first, **in the same
namespace as Certdog**:

```bash
helm repo add mongodb https://mongodb.github.io/helm-charts
helm repo update
helm install mongodb-kubernetes-operator mongodb/mongodb-kubernetes --namespace certdog
```

By default the operator only looks after databases in its own namespace. If it is in another one, the database is
never created, and the other components wait for it. See
[MongoDB's documentation](https://www.mongodb.com/docs/kubernetes/current/) for its options.

The chart then creates a database with three copies, and two database users with passwords it generates. To use
passwords of your own, create a secret for each user with the password under the key ``password``, and name them in
your ``values.yaml``:

```yaml
db:
  managed:
    user:                       # the user Certdog connects as
      passwordSecret:
        create: false
        name: my-user-secret
    admin:                      # the database administrator
      passwordSecret:
        create: false
        name: my-admin-secret
```

### External

Create a secret with the database's connection string, under the key ``connectionString.standardSrv``. Despite the
key's name, it can be either kind of connection string (``mongodb://`` or ``mongodb+srv://``):

```bash
kubectl create secret generic certdog-database --namespace certdog \
  --from-literal=connectionString.standardSrv='mongodb+srv://user:password@db.example.com/certdog?authSource=admin'
```

It must include the username and password, the name of the database, and any authentication options such as
``authSource``. Then name the secret in your ``values.yaml``:

```yaml
db:
  external:
    userUriSecret: certdog-database
```

## 3. Choose how Certdog is reached

The chart connects Certdog to a gateway you have created with the
[Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/). It does not create the gateway. Cloud providers have their
own (for Google, see [Deploying to GKE](deploying_to_gke.html)). On other clusters you install one, such as
[Envoy Gateway](https://gateway.envoyproxy.io/) or [kgateway](https://kgateway.dev/).

This gateway listens for HTTP and HTTPS. The secret ``certdog-tls`` holds the certificate for its address:

```yaml
# gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: certdog-gateway
  namespace: certdog
spec:
  gatewayClassName: <your gateway's class>
  listeners:
  - name: http
    protocol: HTTP
    port: 80
  - name: https
    protocol: HTTPS
    port: 443
    tls:
      certificateRefs:
      - name: certdog-tls
```

```bash
kubectl create secret tls certdog-tls --namespace certdog --cert=certdog.crt --key=certdog.key
kubectl apply -f gateway.yaml
```

The console, API, ACME and EST use HTTPS, and requests to them over HTTP are redirected. OCSP, SCEP and CRLs use HTTP.

If devices will use **EST**, see [EST on Kubernetes](#est-on-kubernetes) before going further. If they will renew their
certificates with it, the gateway needs one more listener.

## 4. Choose storage for CRLs

The API writes the CRLs of your local CAs to a volume, and the **crl** component publishes them from it. More than one pod
uses the volume at once, usually on different nodes, so it needs a storage class that supports **ReadWriteMany**. The
default class of most clusters does not, as it provides disks that only one node can use.

| Cluster | A suitable storage class |
|---|---|
| Azure (AKS) | ``azurefile-csi`` |
| Google (GKE) | ``standard-rwx``, with the Filestore CSI driver turned on |
| Amazon (EKS) | One you create for Amazon EFS |
| Your own | One for NFS, CephFS or similar |

List the classes you have with ``kubectl get storageclass``, and set yours in ``values.yaml``. Without this, the chart asks
for a class called ``standard``:

```yaml
crl:
  volume:
    storageClassName: azurefile-csi
    capacity: 1G
```

Certdog's containers do not run as root. If the log of the **api** says that it cannot write a CRL, the volume belongs to
another user. For most kinds of storage this corrects it:

```yaml
api:
  podSecurityContext:
    fsGroup: 1001
```

When you create a local CA, its CRL file must be in the folder where the volume is, ``/workspace/crlwebapps/certdog#crl``.
For example, ``/workspace/crlwebapps/certdog#crl/issuing-ca.crl`` is published at
``http://<host>/certdog/crl/issuing-ca.crl``.

## 5. Install Certdog

Create a ``values.yaml`` with your choices. For a managed database and the gateway above:

```yaml
# values.yaml
all:
  image:
    repository: <registry address>
    secrets:
    - name: certdog-registry
  gateway:
    gateways:
      certdog-gateway: {}       # the name of your gateway
crl:
  volume:
    storageClassName: <a ReadWriteMany storage class>
```

Then install:

```bash
helm install certdog oci://<registry address>/helm/certdog --version 2.0.0 \
  --namespace certdog -f values.yaml
```

Keep ``values.yaml``: you need it for every upgrade. See [Customising with Helm](customising_with_helm.html) for what
else it can set.

The first start takes a few minutes, as the database is created first and the other components wait for it. Watch it
with:

```bash
kubectl get pods --namespace certdog --watch
```

It is ready when every pod is ``Running`` and its ``READY`` column is full, e.g. ``1/1``. The pod that sets up the
database finishes as ``Completed``.

## 6. Back up the master password

{: .note }
> Do this straight away. Without the master password, the keys and passwords in your database cannot be recovered,
> even from a backup

The chart generates a *master password*, which protects the secrets in the database, and keeps it in the secret
``certdog-master-password``. Read it, and store it somewhere safe outside the cluster:

```bash
kubectl get secret certdog-master-password --namespace certdog -o jsonpath='{.data.password}' | base64 -d
```

It is only generated the first time, and is kept if Certdog is uninstalled. To choose your own instead, create a
secret with it under the key ``password`` before installing, and set:

```yaml
masterPasswordSecret:
  create: false
  name: my-master-password
```

## 7. Log in

Go to ``https://<host>/certdog/ui/`` and log in as **admin** with the password **password**. You are asked to choose a
new password straight away.

### The Certdog API address

When you create an ACME, EST, OCSP or SCEP service in the console, it has a setting for the address of the Certdog API.
The default only works when everything is on one server. On Kubernetes, use the API's address inside the cluster:

```
http://api-certdog/certdog/api/
```

This is for a release named ``certdog``, as above. For another name, find the API's service with
``kubectl get services --namespace certdog``.

## Running more than one copy

By default there is one copy of each component. If it stops, or its node does, that part of Certdog is unavailable until
Kubernetes has started another, which takes a minute or more. For production, run at least two:

```yaml
all:
  replicas: 2
  resources:
    requests:
      cpu: 250m
      memory: 768Mi
    limits:
      memory: 1Gi

api:
  replicas: 3
```

Requests are then shared between the copies, by the gateway and by Kubernetes. Nothing else needs setting up: the copies
keep everything in the database, so a user who logs in to one is logged in to all of them.

Always set a memory limit for the Java components (all but **ui** and **crl**), as each sizes itself to its limit. 1Gi is
enough for most installations.

The chart also does the following, so that restarts are not noticed:

| | Setting |
|---|---|
| Puts the copies of a component on different nodes where it can | ``topologySpreadConstraints`` |
| Lets only one copy at a time be stopped for planned maintenance, such as draining a node. The database is included | ``podDisruptionBudget.enabled`` |
| Keeps a copy that is being stopped working for 10 seconds, while the gateway stops sending it requests (Kubernetes 1.30 or later) | ``preStopSleepSeconds`` |
| Gives each copy 5 minutes to start before restarting it | ``probes.startup.failureThreshold`` |

What happens when something fails:

* **A pod stops**: the others carry on. A request it was answering fails, and can be sent again
* **The database's primary stops**: another copy takes over, usually within about 10 seconds. Requests wait until it has
* **A node is lost**: Kubernetes notices after about 40 seconds. Until then some requests are still sent to pods on it, and
  time out

The gateway needs more than one copy too. See its own documentation.

## Keys in an HSM (PKCS#11)

> From version: 2.0.0

[Key stores](keystores.html) can use an HSM through its PKCS#11 library, as on Windows and Linux. Because any copy of the
**api** may issue a certificate, and any copy of **ocsp** may sign a response, the HSM must be one they can all reach, such
as a network or cloud HSM.

The HSM's library must be in the ``api`` and ``ocsp`` pods. Make an image containing the library for Linux and what it
needs, copy it into the pods as they start, and set any environment variables it uses:

```yaml
api:
  sidecars: &hsm-library
    hsm-library:                       # runs before Certdog starts
      image: <registry address>/hsm-client:1.0
      command: ["cp", "-r", "/opt/hsm/.", "/hsm"]
      volumeMounts:
      - name: hsm-library
        mountPath: /hsm
  extraVolumes: &hsm-volumes
    hsm-library:
      emptyDir: {}
  extraVolumeMounts: &hsm-mounts
  - name: hsm-library
    mountPath: /opt/hsm
    readOnly: true
  extraEnv: &hsm-env
  - name: HSM_CONFIG                   # as your HSM's documentation says
    value: /opt/hsm/hsm.conf

ocsp:
  sidecars: *hsm-library
  extraVolumes: *hsm-volumes
  extraVolumeMounts: *hsm-mounts
  extraEnv: *hsm-env
```

If the library's configuration has a password or key, keep it in a Kubernetes secret and mount that instead.

Then add a PKCS#11 key store in Certdog with the library's path in the pod, such as ``/opt/hsm/libhsm.so``, and create your
CAs in it.

## EST on Kubernetes

> From version: 2.0.0

With nothing else set up, devices can use EST through the gateway to **enrol** with a secret or password. They cannot
**re-enrol** (renew), or log in with a certificate.

This is because a device proves who it is when it renews by presenting its current certificate as it connects. The
gateway is what it connects to, so EST never sees the certificate.

The answer is to give EST its own host name, and have the gateway pass connections for that name straight to EST
without opening them. It uses the same gateway and the same port.

1. Choose a name, such as ``est.example.com``, and point it at the gateway in your DNS
2. Create a secret with a certificate for that name:

   ```bash
   kubectl create secret tls est-tls --namespace certdog --cert=est.crt --key=est.key
   ```

3. Add a listener to the gateway:

   ```yaml
   - name: tls-passthrough
     protocol: TLS
     port: 443
     hostname: est.example.com
     tls:
       mode: Passthrough
   ```

4. Add this to your ``values.yaml``, and install or [upgrade](#upgrading):

   ```yaml
   est:
     tls:
       secretName: est-tls
       hostnames:
       - est.example.com
   ```

5. Set the **Server Address** of each [EST service](est.html) in Certdog to ``https://est.example.com``

EST reads its certificate when it starts. After renewing it, restart EST:

```bash
kubectl rollout restart deployment/est-certdog --namespace certdog
```

With this, the address EST's log gives for a device is the gateway's.

The gateway must support the Gateway API's ``TLSRoute``. This has been tested with Envoy Gateway. If yours does not
support it, leave out ``hostnames`` and give EST its own load balancer instead:

```yaml
est:
  tls:
    secretName: est-tls
  service:
    type: LoadBalancer
```

If you do not use EST, turn it off with ``est.enabled: false``.

## Upgrading

Back up the database first. Then upgrade with the same ``values.yaml`` and the new version:

```bash
helm upgrade certdog oci://<registry address>/helm/certdog --version <new version> \
  --namespace certdog -f values.yaml
```

If your ``values.yaml`` sets ``all.image.version``, remove it or change it to the new version. Otherwise the old images
are used.

**From 1.17 to 2.0.0**: EST is new, and is installed unless you turn it off. If its image cannot be downloaded, ask
Support to add EST to your registry access.

## Troubleshooting

To find out why a pod is not running, look at its events and then its log:

```bash
kubectl describe pod <pod name> --namespace certdog
kubectl logs <pod name> --namespace certdog
```

| What you see | Likely cause |
|---|---|
| ``ImagePullBackOff`` or ``ErrImagePull`` | The cluster cannot download the image. Check the registry secret from step 1, ``all.image.repository`` and ``all.image.secrets``. If it is only one component, ask Support whether your access includes it |
| ``Init:CreateContainerConfigError`` just after installing | Normal for the first few minutes: the pods are waiting for the database to be created. If it lasts longer, look at the ``db-certdog`` pods |
| Pods stay at ``Init:0/1`` | They are waiting for the database. If there are no ``db-certdog`` pods, the MongoDB operator is not installed, or is in another namespace |
| ``crl-certdog`` and ``api-certdog`` pods stay at ``Pending`` | The volume for CRLs has not been created. See [Choose storage for CRLs](#4-choose-storage-for-crls), and ``kubectl describe pvc crl-certdog --namespace certdog`` |
| Pods keep restarting before they are ready | They need longer to start than they are given. Give them more CPU, or raise ``all.probes.startup.failureThreshold`` (each one is 10 seconds) |
| ``OOMKilled`` | The memory limit is too low. Use at least 1Gi for the Java components |
| The gateway answers 404 | The address is wrong (they all start with ``/certdog/``, except EST), or the gateway's name in ``values.yaml`` is not the same as the gateway's |
| EST answers ``EST requires HTTPS`` | The device connected over HTTP, or a proxy in front of EST does not send the ``X-Forwarded-Proto`` header |
| EST answers ``Re-enrollment requires authentication with the current certificate`` | EST cannot see the device's certificate. See [EST on Kubernetes](#est-on-kubernetes) |
| OCSP requests fail with ``426 Upgrade Required`` | The client uses HTTP/1.0 (``openssl ocsp`` does), which gateways based on Envoy refuse. See below |

### OCSP clients that use HTTP/1.0

With Envoy Gateway, allow HTTP/1.0 on the HTTP listener as follows. Other gateways have their own setting:

```yaml
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: ClientTrafficPolicy
metadata:
  name: allow-http10
  namespace: certdog
spec:
  targetRefs:
  - group: gateway.networking.k8s.io
    kind: Gateway
    name: certdog-gateway
    sectionName: http
  http1:
    http10: {}
```

## Before using it in production

* Back up the database and the master password, and test restoring them
* Run [more than one copy](#running-more-than-one-copy) of each component
* Use a certificate your users' computers trust on the gateway
* Kubernetes does not encrypt secrets by default. [Turn this on](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/), and limit who can read secrets in the ``certdog`` namespace
* Traffic between the components inside the cluster is not encrypted. If yours must be, use a service mesh

See Kubernetes' own guide to [production clusters](https://kubernetes.io/docs/setup/production-environment/).

## Installing without Helm

If you cannot install with Helm, you can use it to write out plain manifests and apply those instead:

```bash
helm template certdog oci://<registry address>/helm/certdog --version 2.0.0 \
  --namespace certdog -f values.yaml > certdog.yaml
kubectl apply --namespace certdog -f certdog.yaml
```

Create your own secrets for the master password and both database users first, as above, with ``create: false``.
Otherwise new passwords are generated each time you run this, and replace the ones in use.

## Next steps

* [Customising with Helm](customising_with_helm.html)
* [Integration with cert-manager](integration_with_cert_manager.html)
