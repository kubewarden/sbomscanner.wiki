# SBOMbastic Quick Start

Welcome to the SBOMbastic Quick Start!

This guide will walk you through the following steps:

- ✅ Deploying the SBOMbastic stack in a Kubernetes cluster

- 🚀 Running an automated image scan using a `Registry` custom resource

- 🔍 Querying generated `SBOM` and `VulnerabilityReport` resources using real-world metadata

- 📄 Viewing and inspecting the full contents of reports using `kubectl`

---

## Requirements

Before deployment, you need to prepare the following:

- A Kubernetes cluster (you can simply run a [kind](https://kind.sigs.k8s.io/) cluster)
- `helm` installed locally
- `kubectl` installed locally
- `cert-manager` installed in the cluster

To install cert-manager, you can run the following commands:
```bash
helm repo add jetstack https://charts.jetstack.io

helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace
```
Or simply run
```
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.18.2/cert-manager.yaml
```

> 🧠 For more information on configuring cert-manager, please visit the [cert-manager documentation](https://cert-manager.io/docs/installation/)

---

## Deploy SBOMbastic
Follow these simple steps from your local machine to get SBOMbastic up and running:

### Create namespace
SBOMbastic runs securely even under the strictest PSA settings. You can use the restricted profile as shown:

```bash
kubectl create namespace sbombastic
kubectl label namespace sbombastic pod-security.kubernetes.io/enforce=restricted
```
These labels enforce the Restricted Pod Security Admission (PSA) profile, ensuring the stack runs under the most secure default settings.
> 🧠 For more details about Pod Security Admission (PSA), please visit the [PSA documentation](https://kubernetes.io/docs/concepts/security/pod-security-admission/).

### Install Helm chart
```bash
helm repo add sbombastic https://rancher-sandbox.github.io/sbombastic
helm repo update
helm install sbombastic sbombastic/sbombastic \
  --namespace sbombastic \
  --f your-custom-value.yaml \
  --wait
```
SBOMbastic provides a [default values.yaml](https://github.com/rancher-sandbox/sbombastic/blob/main/charts/sbombastic/values.yaml) file when installed via Helm. You can customize installation either:
- Providing your own values.yaml file
- Using the --set flag to override specific values directly in the command line.

> 🧠 if you'd like to tailor the setup to your needs, the next section outlines the available configuration options.

### Optional Helm Configuration
The chart supports many customization, including:

- Image versions, replica counts, and log levels for each component
- Persistent Volume Claim (PVC) settings for the storage backend
- NATS configuration for JetStream and secure communication
> 🧠 By default, SBOMbastic enables JetStream and secures communication using mutual TLS (mTLS). Unless you have specific requirements, there is no need to modify these defaults.

### Verify the Deployment
After installation, ensure all pods are running:
```bash
kubectl get pods -n sbombastic
```
Example output:
```bash
sbombastic           sbombastic-controller-7f568c88dc-bmjgs       1/1     Running
sbombastic           sbombastic-controller-7f568c88dc-gcgbn       1/1     Running
sbombastic           sbombastic-controller-7f568c88dc-q7hbh       1/1     Running
sbombastic           sbombastic-nats-0                            2/2     Running
sbombastic           sbombastic-nats-1                            2/2     Running
sbombastic           sbombastic-nats-2                            2/2     Running
sbombastic           sbombastic-storage-5f596cd8f8-4t7z8          1/1     Running
sbombastic           sbombastic-worker-d9d68c5c-5dtck             1/1     Running
sbombastic           sbombastic-worker-d9d68c5c-qcp7n             1/1     Running
sbombastic           sbombastic-worker-d9d68c5c-tlpgm             1/1     Running
```

### ✅ Summary
At this point, your SBOMBastic deployment is up and running successfully. You're now ready to begin scanning images and generating reports!

---

## Run a Scan
In this section, you’ll learn how to create a registry source and trigger an automated scan.

### Prepare a `registry.yaml` file
Before running a scan, you need to define a `Registry` custom resource for SBOMbastic to fetch images.

```yaml
apiVersion: sbombastic.rancher.io/v1alpha1
kind: Registry
metadata:
  name: test-registry
  namespace: default
spec:
  uri: ghcr.io
  repositories:
    - rancher-sandbox/sbombastic/test-assets/golang
```

### Create the Registry CR

```bash
kubectl apply -f registry.yaml
```

Here’s an improved and more polished version of your section:


### Create a ScanJob CR

The `ScanJob` CR tells SBOMbastic which registry to scan.

#### 📄 Example: `scan-job.yaml`

```yaml
apiVersion: sbombastic.rancher.io/v1alpha1
kind: ScanJob
metadata:
  name: test-scanjob
  namespace: default
spec:
  registry: test-registry
```

### Wait for Results
Once the scan completes, check the generated SBOMs and vulnerability reports:

```bash
kubectl get sbom -n default
kubectl get vulnerabilityreport -n default
```

You should see output like:

```bash
NAME                                                               CREATED AT
2ca3e0b033d523509544cb6f31c626af2a710d7dbcc15cb9dffced2e4634d69b   2025-06-10T10:26:38Z
...
```

### ✅ Summary
You've successfully created a real-world Registry resource and triggered an automated scan.

Next, we'll show you how to query and explore the generated SBOM and vulnerability reports using real-world examples.

---

## Querying SBOM and VulnerabilityReport Resources
In this section, you’ll learn how to query SBOMbastic resources using metadata fields.

We’ll walk through three major steps:

1. Understand the supported query fields

2. Use `kubectl get --field-selector` to filter the target SBOM and VulnerabilityReport resources

3. Use `kubectl describe` to read the full details of a specific report


### Supported `.spec.imageMetadata` Fields

Both the `SBOM` and `VulnerabilityReport` custom resources share a common `spec.imageMetadata` field, which contains metadata about the scanned image.
These fields are useful when filtering resources with `kubectl get --field-selector`.

| Field         | Type   | Description                                                                               |
| ------------- | ------ | ----------------------------------------------------------------------------------------- |
| `registry`    | string | Name of the `Registry` object.                                                            |
| `registryURI` | string | Full URI of the registry where the image is hosted. Example: `registry-1.docker.io:5000`. |
| `repository`  | string | The image repository path. Example: `rancher/sbombastic`.                                 |
| `tag`         | string | The image tag. Example: `latest`, `v1.2.3`.                                               |
| `platform`    | string | The image platform, in OS/ARCH format. Example: `linux/amd64`.                            |
| `digest`      | string | The SHA256 digest that uniquely identifies the image.                                     |

> 🧠 These fields are available on both `SBOM` and `VulnerabilityReport` resources and are consistent across both kinds.

### 🔍 Query Examples
Now that you know the available fields, let's walk through a few practical examples.

### 📘 Example: Get all vulnerability reports from a specific repository and platform

Use the following command to list all `VulnerabilityReport` resources for images from the `rancher-sandbox/sbombastic/test-assets/golang` repository, built for the `amd64` platform:

```bash
kubectl get vulnerabilityreport \
  -n default \
  --field-selector='spec.imageMetadata.repository=rancher-sandbox/sbombastic/test-assets/golang,spec.imageMetadata.platform=linux/amd64'
```

**Example output:**

```bash
NAME                                                               CREATED AT
dfe56d8371e7df15a3dde25c33a78b84b79766de2ab5a5897032019c878b5932   2025-06-23T04:35:16Z
...
```


### 📘 Example: Get SBOMs from the same repository with a specific tag and platform
If you're looking for the all SBOMs of images tagged `1.12-alpine` and built for `amd64`, you can run:

```bash
kubectl get sbom \
  -n default \
  --field-selector='spec.imageMetadata.repository=rancher-sandbox/sbombastic/test-assets/golang,spec.imageMetadata.tag=1.12-alpine,spec.imageMetadata.platform=linux/amd64'
```

**Example output:**

```bash
NAME                                                               CREATED AT
dfe56d8371e7df15a3dde25c33a78b84b79766de2ab5a5897032019c878b5932   2025-06-23T04:34:41Z
```


### 📄 View Report/SBOM Details
Once you identify a resource name from the output above, use kubectl describe to read the full contents:
```bash
kubectl describe sbom -n default <report-name>
kubectl describe vulnerabilityreport -n default <report-name>
```

### How to remove CRDs manually (Cluster-Admin only)
> ⚠️ Warning:  Make sure you have backed up any important data before proceeding!

```bash
# Example: delete the 'registries' CRD and all associated CRs
kubectl delete crd registries.sbombastic.rancher.io
```
After running the command, the Kubernetes will drop the CRD and all its CR objects.

### ✅ Summary
With this approach, you can confidently query SBOMbastic resources using real-world metadata -- no need to memorize long hashes.

## 🎉 Congratulations!
You've just completed the SBOMbastic quick start guide!
In this document, you successfully:
1. Set up SBOMbastic from scratch
2. Created a `Registry` custom resource to automate image scanning
3. Used custom metadata fields to query `SBOM` and `VulnerabilityReport` resources
4. Described and reviewed the details of the generated `SBOM` and `VulnerabilityReport`