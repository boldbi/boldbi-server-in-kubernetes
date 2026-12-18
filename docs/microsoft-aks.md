# Deploy Bold BI on Azure AKS using kubectl

This guide explains how to deploy Bold BI on Microsoft Azure Kubernetes Service (AKS) using `kubectl` and the Kubernetes manifests in this repository.

> **Prefer Helm?** See [Deploy Bold BI using Helm](../helm/README.md). Helm keeps all of your settings in one file and makes upgrades easier.

## Contents

1. [Before you begin](#before-you-begin)
2. [Step 1: Download the deployment files](#step-1-download-the-deployment-files)
3. [Step 2: Configure storage](#step-2-configure-storage)
4. [Step 3: Prepare the cluster](#step-3-prepare-the-cluster)
5. [Step 4: Create the namespace, secrets, and configuration](#step-4-create-the-namespace-secrets-and-configuration)
6. [Step 5: Configure the ingress](#step-5-configure-the-ingress)
7. [Step 6: Set the application URL](#step-6-set-the-application-url)
8. [Step 7: Deploy Bold BI](#step-7-deploy-bold-bi)
9. [Step 8: Verify the deployment and open Bold BI](#step-8-verify-the-deployment-and-open-bold-bi)
10. [Next steps](#next-steps)

## Before you begin

* You have created an Azure AKS cluster that meets the [prerequisites](../README.md#prerequisites), and `kubectl` is connected to it. See [Create and connect to a cluster](pre-requisites.md#create-and-connect-to-a-cluster).
* You have chosen a storage option:

  | Option | Storage | When to use |
  | --- | --- | --- |
  | **A (recommended)** | **Azure Blob Storage** (object storage) | All new deployments. No file share or Persistent Volume is needed. |
  | B | Azure Files (file storage) | Only if you cannot use object storage. |

  For Option A, create the bucket and credentials first by following [Azure Blob Storage](storage.md#azure-blob-storage-aks) in the Storage Configuration Guide.
* (Optional) A database server, a domain name, and an SSL certificate are ready.

> **Tip:** Create the cluster, the database, and the storage in the same region and network for the best performance.

## Step 1: Download the deployment files

Create a working folder and download the following files into it.

**Files needed for every deployment:**

| File | Purpose |
| --- | --- |
| [namespace.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/namespace.yaml) | Creates the `bold-services` namespace. |
| [secrets.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/secrets.yaml) | Optional features such as Bing Maps and Azure Application Insights. |
| [db-server-secret.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/db-server-secret.yaml) | (Optional) Database connection details for automatic startup. |
| [license-key-secret.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/license-key-secret.yaml) | (Optional) Bold BI license key. |
| [root-user-details.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/root-user-details.yaml) | (Optional) Administrator account for automatic startup. |
| [log4net_config.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/log4net_config.yaml) | Logging configuration. |
| [branding_config.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/branding_config.yaml) | (Optional) Logos, site name, and site identifier. |
| [bold-services-urls-config.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/bold-services-urls-config.yaml) | Internal service URLs. |
| [hpa.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/hpa.yaml) | Horizontal Pod Autoscaler rules. |
| [service.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/service.yaml) | Kubernetes services for each Bold BI component. |
| [ingress.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/ingress.yaml) | NGINX ingress rules. |

**Files for your storage option. Download one set only:**

| Option | Files |
| --- | --- |
| **A: Azure Blob Storage (recommended)** | [azure_blob_storage_secret.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/azure_blob_storage_secret.yaml), [deployment_without_pv.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/deployment_without_pv.yaml) |
| B: Azure Files | [pvclaim_aks.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/pvclaim_aks.yaml), [deployment.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/deployment.yaml) |

> **Tip:** You can download all common files at once with the following commands (Linux, macOS, or Git Bash):
>
> ```sh
> BASE=https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy
> for f in namespace.yaml secrets.yaml db-server-secret.yaml license-key-secret.yaml root-user-details.yaml log4net_config.yaml branding_config.yaml bold-services-urls-config.yaml hpa.yaml service.yaml ingress.yaml; do curl -fsSLO "$BASE/$f"; done
> ```

## Step 2: Configure storage

### Option A: Azure Blob Storage (recommended)

1. Open `azure_blob_storage_secret.yaml` and enter the values that you collected in the [Storage Configuration Guide](storage.md#azure-blob-storage-aks):

   ```yaml
   stringData:
     BOLD_SERVICES_AZUREBLOB_ACCESSKEY: "<access-key>"
     BOLD_SERVICES_AZUREBLOB_ACCOUNT_NAME: "boldbistorage"
     BOLD_SERVICES_AZUREBLOB_CONTAINER_NAME: "boldbi-appdata"
     BOLD_SERVICES_AZUREBLOB_CONNECTION_TYPE: "default"
     BOLD_SERVICES_AZUREBLOB_STORAGE_URI: "https://boldbistorage.blob.core.windows.net"
     BOLD_SERVICES_STORAGETYPE: "1"   # Do not change
   ```

2. Save the file. You will apply it in [Step 4](#step-4-create-the-namespace-secrets-and-configuration).

> **Do not** use `pvclaim_aks.yaml` or `deployment.yaml` with this option. `deployment_without_pv.yaml` reads the storage settings from the `azure-blob-storage-secret` Secret and does not mount a volume.

### Option B: Azure Files

Two kinds of Azure file share are supported:

* **NFS (preferred):** Create the share as described in [AKS file storage: NFS](pre-requisites.md#nfs-preferred), then download and use [pvclaim_aks_nfs.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/pvclaim_aks_nfs.yaml) instead of `pvclaim_aks.yaml`. Replace `<storageaccountname>`, `<filesharename>`, and `<hostname of the fileshare>` with your values.
* **SMB:** Create the share and encode the account name and key in Base64 as described in [AKS file storage: SMB](pre-requisites.md#smb). Open `pvclaim_aks.yaml` and replace `<base64_azurestorageaccountname>`, `<base64_azurestorageaccountkey>`, and `<file_share_name>` with your values. You can also change the storage size.

  ![PV Claim](images/aks_pvclaim.png)

## Step 3: Prepare the cluster

### Install an ingress controller

Install the NGINX ingress controller and allow snippet annotations:

```sh
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.3/deploy/static/provider/cloud/deploy.yaml
```

```sh
# Linux / macOS
kubectl patch configmap ingress-nginx-controller -n ingress-nginx -p '{"data":{"allow-snippet-annotations":"true"}}' --type=strategic

# Windows PowerShell
kubectl patch configmap ingress-nginx-controller -n ingress-nginx -p '{\"data\":{\"allow-snippet-annotations\":\"true\"}}' --type=strategic
```

> The Ingress NGINX Controller project is retired as of March 2026. To use Traefik, Istio, or Kong instead, see [Load balancing](pre-requisites.md#load-balancing).

## Step 4: Create the namespace, secrets, and configuration

1. **(Optional) Fill in the secrets.** If you fill in these files, Bold BI configures itself automatically on first start. If you leave them empty, you will enter the same details in the browser during [application startup](https://help.boldbi.com/embedded-bi/application-startup).

   | File | What to enter |
   | --- | --- |
   | `db-server-secret.yaml` | Database type (`postgresql`, `mssql`, `mysql`, or `oracle`), host, port, user name, password, and (optionally) database name and schema. |
   | `license-key-secret.yaml` | Your Bold BI license key. |
   | `root-user-details.yaml` | Email address and password of the first administrator. The password must have at least 6 characters, including an uppercase letter, a lowercase letter, a number, and a special character. |
   | `secrets.yaml` | To use the **Bing Maps** widget, set `widget_bing_map_enable_secret` to `"true"` and enter your API key in `widget_bing_map_api_key_secret`. |

2. **Go to the folder** that contains the downloaded files.

3. **Create the namespace:**

   ```sh
   kubectl apply -f namespace.yaml
   ```

4. **Create the secrets:**

   ```sh
   kubectl apply -f secrets.yaml
   kubectl apply -f license-key-secret.yaml
   kubectl apply -f db-server-secret.yaml
   kubectl apply -f root-user-details.yaml
   ```

   **Option A only:** create the storage secret:

   ```sh
   kubectl apply -f azure_blob_storage_secret.yaml
   ```

5. **Create the configuration maps:**

   ```sh
   kubectl apply -f log4net_config.yaml
   kubectl apply -f branding_config.yaml
   kubectl apply -f bold-services-urls-config.yaml
   ```

## Step 5: Configure the ingress

1. **(Optional) Use your own domain.** Open `ingress.yaml`, uncomment the `host` line, and replace `example.com` with your domain name.

2. **(Optional) Enable HTTPS.** If you have an SSL certificate for your domain:

   1. Create a TLS secret:

      ```sh
      kubectl create secret tls bold-tls -n bold-services --key <key-path> --cert <certificate-path>
      ```

   2. In `ingress.yaml`, uncomment the `tls` section and replace `example.com` with your domain name.

   ![ingress DNS](images/ingress_yaml.png)

3. **Apply the ingress:**

   ```sh
   kubectl apply -f ingress.yaml
   ```

4. **Get the ingress address.** Run the following command until a value appears in the `ADDRESS` column:

   ```sh
   kubectl get ingress -n bold-services
   ```

   ![Ingress Address](images/ingress_address.png)

5. **Map your domain.** If you set a domain in `ingress.yaml`, create a DNS record that points the domain to the ingress IP address. If you do not have a domain, you can use the ingress address directly.

## Step 6: Set the application URL

1. Open the deployment file for your storage option:
   * **Option A:** `deployment_without_pv.yaml`
   * **Option B:** `deployment.yaml`

2. Replace `<application_base_url>` with the URL that users will use to open Bold BI, including `http://` or `https://`. For example:
   * `https://bi.example.com`
   * `http://bi.example.com`
   * `http://<ingress-address>`

3. **(Optional) Choose the client libraries.** All optional client libraries are installed by default. To install only some of them, edit the `INSTALL_OPTIONAL_LIBS` value as a comma-separated list. Read [Consent to deploy client libraries](consent-to-deploy-client-libraries.md) before you change this value.

   <img src="images/deployment_yaml.png" alt="INSTALL_OPTIONAL_LIBS in the deployment file" style="display: block; margin: 0 auto" />

## Step 7: Deploy Bold BI

Run the commands for your storage option.

**Option A: Azure Blob Storage (recommended)**

```sh
kubectl apply -f deployment_without_pv.yaml
kubectl apply -f hpa.yaml
kubectl apply -f service.yaml
```

**Option B: Azure Files**

```sh
kubectl apply -f pvclaim_aks.yaml
kubectl apply -f deployment.yaml
kubectl apply -f hpa.yaml
kubectl apply -f service.yaml
```

## Step 8: Verify the deployment and open Bold BI

1. Watch the pods until every pod shows `Running` and `READY` shows `1/1`. The first start can take several minutes while images are downloaded.

   ```sh
   kubectl get pods -n bold-services -w
   ```

   ![Pod status](images/pod_status.png)

2. Open the application URL from [Step 6](#step-6-set-the-application-url) in a browser.

3. If you did not fill in the secrets in Step 4, complete the [application startup](https://help.boldbi.com/embedded-bi/application-startup) in the browser.

4. **Option A only:** open your Azure Blob Storage bucket or container in the cloud console and confirm that Bold BI files appear in the root folder.

### Troubleshooting

| Symptom | What to check |
| --- | --- |
| Pods stay in `Init` | `id-web` is not ready yet. Check its logs: `kubectl logs deployment/id-web-deployment -n bold-services`. |
| `id-web` logs show `AccessDenied`, `403`, or `bucket not found` (Option A) | The credentials, bucket or container name, region, or permissions in `azure_blob_storage_secret.yaml` are incorrect. Fix the file, apply it again, and restart the pods: `kubectl rollout restart deployment -n bold-services`. |
| Pods stay in `Pending` (Option B) | The Persistent Volume Claim is not bound. Run `kubectl get pvc -n bold-services` and check the file share details in `pvclaim_aks.yaml`. |
| The browser cannot reach the site | Check that the DNS record points to the ingress address and that `<application_base_url>` matches the URL that you open. |

## Next steps

* [Enable the Upgrade Center](upgrade-center-deployment.md#deploy-upgrade-center-using-kubectl) to install upgrades from the Bold BI administration panel.
* [Configure SSL with cert-manager](FAQ/how-to-manually-configure-ssl-using-cert-manager-in-bold-bi-kubernetes-deployment.md).
* [Upgrade Bold BI](upgrade.md).
* [Deploy Bold BI on AKS with the Azure Application Gateway for Containers (ALB)](FAQ/how-to-deploy-bold-bi-on-aks-with-azure-alb-gateway.md)
* [Migrate an existing file share deployment to Azure Blob Storage](FAQ/how-to-migrate-bold-bi-pv-to-azure-blob-storage.md)
* [Migrate from an Azure SMB file share to an NFS file share](FAQ/how-to-migrate-app_data-from-azure-smb-fileshare-to-nfs-fileshare.md)
