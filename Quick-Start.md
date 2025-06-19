# SBOMbastic Quick Start

Welcome to the SBOMbastic Quick Start!

This guide walks you through the steps required to deploy a SBOMbastic stack in a Kubernetes cluster, and run an example scan at the end of the guide.

---

## Requirements

Before deployment, you need to prepare the following:

* A Kubernetes cluster (you can simply run a [kind](https://kind.sigs.k8s.io/) cluster)
* `helm` installed locally
* `kubectl` installed locally
* `cert-manager` installed in the cluster, you can simply use the following command
```bash
helm repo add jetstack https://charts.jetstack.io

helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace
```

---

## Deploy SBOMbastic

From your local workstation, run the following commands.
Make sure your Kubernetes cluster is running, and `helm` and `cert-manager` are properly set up.

```bash
helm repo add sbombastic https://rancher-sandbox.github.io/sbombastic
helm repo update
helm install sbombastic sbombastic/sbombastic \
  --create-namespace \
  --namespace sbombastic \
  --wait
```

Once deployment is complete, you should see something like this:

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

---

## Run a Scan

Before running a scan, you need to define a `Registry` custom resource for SBOMbastic.

1. Prepare a `registry.yaml` file:

```yaml
apiVersion: sbombastic.rancher.io/v1alpha1
kind: Registry
metadata:
  name: test-registry
  namespace: default
spec:
  uri: ghcr.io
  repositories:
    - rancher-sandbox/sbombastic/test-assets/
```

2. Create the Registry CR:

```bash
kubectl apply -f registry.yaml
```

3. Wait for the SBOM and vulnerability reports to be generated.
   Once ready, you can check them by running:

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

4. To view the details of an SBOM or vulnerability report:

```bash
kubectl describe sbom -n default <report-name>
kubectl describe vulnerabilityreport -n default <report-name>
```

## Examples getting SBOM and VulnerabilityReport
You can use spec.imageMetadata attribute to select the images, see more filed in [image_metadata.go](https://github.com/rancher-sandbox/sbombastic/blob/main/api/storage/v1alpha1/image_metadata.go#L4) 
### Find all the SBOMs with same tag
```bash
kubectl get sbom \
  --field-selector='spec.imageMetadata.tag=v1.17.0'
NAME                                                               CREATED AT
255bcc375435cd769ca7a8d600fa73a69551335906821a14542fca9736eea352   2025-06-15T08:41:43Z
ec0a6737425be7e86da950f72df5b42bf96d24e54d4d18e6f1e1c6ce46b4a1b0   2025-06-15T08:41:43Z
```

### Find all the Vulnerability reports in same repo
```bash
kubectl get vulnerabilityreport \
  --field-selector='spec.imageMetadata.repository=rancher-sandbox/sbombastic/test-assets'
NAME                                                               CREATED AT
2ca3e0b033d523509544cb6f31c626af2a710d7dbcc15cb9dffced2e4634d69b   2025-06-10T10:26:38Z
eb65513cae7c6c7789129098c91e89feb52d4c9da678d01ab148526301218f78   2025-06-10T10:26:39Z
```


