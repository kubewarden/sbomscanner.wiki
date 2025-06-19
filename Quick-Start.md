# SBOMbastic Quick Start

Welcome to the SBOMbastic Quick Start!

This guide walks you through the steps required to deploy a SBOMbastic stack in a Kubernetes cluster, and run an example scan at the end of the guide.

---

## Requirements

Before deployment, you need to prepare the following:

* A Kubernetes cluster (you can simply run a [kind](https://kind.sigs.k8s.io/) cluster)
* `helm` installed locally
* `kubectl` installed locally
* `cert-manager` installed in the cluster

  * To see options on how to customize the cert-manager installation, see the [cert-manager documentation](https://cert-manager.io/docs/installation/)

---

## Deploy SBOMbastic

From your local workstation, run the following commands.
Make sure your Kubernetes cluster is running, and `helm` and `cert-manager` are properly set up.

```bash
helm repo add sbombastic https://rancher-sandbox.github.io/sbombastic
helm repo update
helm install sbombastic sbombastic/sbombastic \
  --create-namespace \
  --namespace sbombastic
```

You can check the deployment status by running:

```bash
kubectl get pods -n sbombastic
```

You should see something like this:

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
  uri: registry-url
  repositories:
    - nginx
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


Vulnerability Report Example:

```bash
kubectl describe vulnerabilityreport -n default 2338be8b5bac3f84f5639a215c35b9b24a942b7258ef3aad48ef2d6cc80a2226

Name:         2338be8b5bac3f84f5639a215c35b9b24a942b7258ef3aad48ef2d6cc80a2226
Namespace:    default
Labels:       app.kubernetes.io/managed-by=sbombastic
              app.kubernetes.io/part-of=sbombastic
Annotations:  <none>
API Version:  storage.sbombastic.rancher.io/v1alpha1
Kind:         VulnerabilityReport
Metadata:
  Creation Timestamp:  2025-06-18T15:43:35Z
  Owner References:
    API Version:           storage.sbombastic.rancher.io/v1alpha1
    Block Owner Deletion:  true
    Controller:            true
    Kind:                  SBOM
    Name:                  2338be8b5bac3f84f5639a215c35b9b24a942b7258ef3aad48ef2d6cc80a2226
    UID:                   df49f33c-0881-43a9-bd87-6ae501b181bb
  Resource Version:        1
  UID:                     864756a8-a805-4f4d-9dd7-f54ce78d7613
Spec:
  Image Metadata:
    Digest:        sha256:0d8ce9775a3fa0955875a608a1ba1ab8d08a062f8e0176c7c8e32ac9659a0a23
    Platform:      linux/amd64
    Registry:      test-registry
    Registry URI:  registry-url
    Repository:    nginx
    Tag:           v1.13.0-rc1
  Sarif:
    $schema:  https://raw.githubusercontent.com/oasis-tcs/sarif-spec/main/sarif-2.1/schema/sarif-schema-2.1.0.json
    Runs:
      Column Kind:  utf16CodeUnits
      Original Uri Base Ids:
        ROOTPATH:
          Uri:  file:///
      Results:
        Level:  warning
        Locations:
          Message:
            Text:  manager: golang.org/x/net@v0.24.0
          Physical Location:
            Artifact Location:
              Uri:          manager
              Uri Base Id:  ROOTPATH
            Region:
              End Column:    1
              End Line:      1
              Start Column:  1
              Start Line:    1
        Message:
          Text:  Package: golang.org/x/net
          ....
```

SBOM Example:

```bash
kubectl describe sbom -n default 2338be8b5bac3f84f5639a215c35b9b24a942b7258ef3aad48ef2d6cc80a2226
Name:         2338be8b5bac3f84f5639a215c35b9b24a942b7258ef3aad48ef2d6cc80a2226
Namespace:    default
Labels:       app.kubernetes.io/managed-by=sbombastic
              app.kubernetes.io/part-of=sbombastic
Annotations:  <none>
API Version:  storage.sbombastic.rancher.io/v1alpha1
Kind:         SBOM
Metadata:
  Creation Timestamp:  2025-06-18T15:43:35Z
  Owner References:
    API Version:           storage.sbombastic.rancher.io/v1alpha1
    Block Owner Deletion:  true
    Controller:            true
    Kind:                  Image
    Name:                  2338be8b5bac3f84f5639a215c35b9b24a942b7258ef3aad48ef2d6cc80a2226
    UID:                   41102aa7-aed7-48e5-920c-3005b65322dd
  Resource Version:        1
  UID:                     df49f33c-0881-43a9-bd87-6ae501b181bb
Spec:
  Image Metadata:
    Digest:        sha256:0d8ce9775a3fa0955875a608a1ba1ab8d08a062f8e0176c7c8e32ac9659a0a23
    Platform:      linux/amd64
    Registry:      test-registry
    Registry URI:  registry-url
    Repository:    nginx
    Tag:           v1.13.0-rc1
  Spdx:
    SPDXID:  SPDXRef-DOCUMENT
    Creation Info:
      Created:  2025-06-18T15:43:35Z
      Creators:
        Organization: aquasecurity
        Tool: trivy-dev
    Data License:        CC0-1.0
    Document Namespace:  http://trivy.dev/container_image/registry-url/nginx@sha256:0d8ce9775a3fa0955875a608a1ba1ab8d08a062f8e0176c7c8e32ac9659a0a23-fd1afc91-889c-4e85-a31c-3f0be1e181bd
    Has Extracted Licensing Infos:
      Extracted Text:  This component is licensed under "public-domain"
      License Id:      LicenseRef-abb60753a4b5686d
      Name:            public-domain
    Name:              registry-url/nginx@sha256:0d8ce9775a3fa0955875a608a1ba1ab8d08a062f8e0176c7c8e32ac9659a0a23
    Packages:
      SPDXID:  SPDXRef-Application-65375a7da25ee0d5
      Annotations:
        Annotation Date:        2025-06-18T15:43:35Z
        Annotation Type:        OTHER
        Annotator:              Tool: trivy-dev
        Comment:                Class: lang-pkgs
        Annotation Date:        2025-06-18T15:43:35Z
        Annotation Type:        OTHER
        Annotator:              Tool: trivy-dev
        Comment:                Type: gobinary
      Download Location:        NONE
      Files Analyzed:           false
      Name:                     manager
      Primary Package Purpose:  APPLICATION
      SPDXID:                   SPDXRef-ContainerImage-97d5a2524e7831ae
      Annotations:
        Annotation Date:  2025-06-18T15:43:35Z
        Annotation Type:  OTHER
        Annotator:        Tool: trivy-dev
        Comment:          DiffID: sha256:1a73b54f556b477f0a8b939d13c504a3b4f4db71f7a09c63afbc10acb3de5849
        Annotation Date:  2025-06-18T15:43:35Z
      ....
```


