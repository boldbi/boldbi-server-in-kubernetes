# Deploy Bold BI using Helm

This guide explains how to install [Bold BI](https://www.boldbi.com/) on a Kubernetes cluster with the Bold BI Helm chart. It covers Amazon EKS, Azure AKS, Oracle OKE, Google GKE, Alibaba ACK, and on-premises clusters.

To deploy Bold BI and Bold Reports together, see [Common deployment using Helm](bold-common/README.md).

## Contents

1. [Before you begin](#before-you-begin)
2. [Step 1: Add the Bold BI Helm repository](#step-1-add-the-bold-bi-helm-repository)
3. [Step 2: Prepare your values.yaml](#step-2-prepare-your-valuesyaml)
4. [Step 3: Configure storage](#step-3-configure-storage)
5. [Step 4: (Optional) Configure automatic application startup](#step-4-optional-configure-automatic-application-startup)
6. [Step 5: Install Bold BI](#step-5-install-bold-bi)
7. [Step 6: Verify the deployment and open Bold BI](#step-6-verify-the-deployment-and-open-bold-bi)
8. [Upgrade](#upgrade)
9. [Uninstall](#uninstall)
10. [Configuration reference](#configuration-reference)

## Before you begin

Make sure that the following are ready:

| Requirement | Details |
| --- | --- |
| **Tools** | [Helm](https://helm.sh/docs/intro/install/) and [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl) are installed. |
| **Cluster** | A Kubernetes cluster (1.29 or later) that meets the [prerequisites](../README.md#prerequisites), with `kubectl` connected to it. See [Create and connect to a cluster](docs/pre-requisites.md#create-and-connect-to-a-cluster). |
| **Storage** | **Object storage (recommended for EKS, AKS, and OKE):** an Amazon S3 bucket, Azure Blob container, or OCI Object Storage bucket and its credentials. See the [Storage Configuration Guide](../docs/storage.md).<br/>**File storage (GKE, ACK, on-premises):** a ReadWriteMany file share. See [File storage](docs/pre-requisites.md#file-storage). |
| **Ingress controller** | An ingress controller is installed. The provider values files use **Traefik** by default. To use NGINX, Istio, Kong, or an ALB, change `loadBalancer.type`. See [Load balancing](docs/pre-requisites.md#load-balancing). |
| **Application URL** | The [ingress IP address](docs/pre-requisites.md#get-ingress-ip), or a domain name that points to it. |
| **Database** (optional) | A PostgreSQL, SQL Server, MySQL, or Oracle server, if you want Bold BI to configure itself automatically. |

> **Tip:** For the best performance, create the cluster, the database, and the storage in the same region and network.

## Step 1: Add the Bold BI Helm repository

```sh
helm repo add boldbi https://boldbi.github.io/boldbi-server-in-kubernetes
helm repo update
```

Confirm that the chart is available:

```console
$ helm search repo boldbi
NAME            CHART VERSION   APP VERSION     DESCRIPTION
boldbi/boldbi   17.3.14         17.3.14         Embed powerful analytics inside your apps and t...
```

<details>
<summary><b>Troubleshooting: "404 Not Found" when running <code>helm repo update</code></b></summary>

If you see an error like this:

```console
...Unable to get an update from the "boldbi" chart repository (https://boldbi.github.io/boldbi-kubernetes):
        failed to fetch https://boldbi.github.io/boldbi-kubernetes/index.yaml : 404 Not Found
```

the repository was added with an old URL. Remove it and add it again:

```sh
helm repo remove boldbi
helm repo add boldbi https://boldbi.github.io/boldbi-server-in-kubernetes
helm repo update
```

</details>

## Step 2: Prepare your values.yaml

All of your settings go into one `values.yaml` file. Download the starter file for your cluster and save it as, for example, `my-values.yaml`:

| Cluster | Starter values file |
| --- | --- |
| Amazon EKS | [eks-values.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/helm/custom-values/eks-values.yaml) |
| Amazon EKS with an Application Load Balancer | [eks-alb-values.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/helm/custom-values/eks-alb-values.yaml) |
| Azure AKS | [aks-values.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/helm/custom-values/aks-values.yaml) |
| Oracle OKE | [oke-values.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/helm/custom-values/oke-values.yaml) |
| Google GKE | [gke-values.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/helm/custom-values/gke-values.yaml) |
| Alibaba ACK | [ack-values.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/helm/custom-values/ack-values.yaml) |
| On-premises | [onpremise-values.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/helm/custom-values/onpremise-values.yaml) |

Then set the **required** values:

| Value | Description | Example |
| --- | --- | --- |
| `appBaseUrl` | The URL that users will use to open Bold BI, including `http://` or `https://`. | `https://bi.example.com` |
| `clusterProvider` | Your cluster type. It is already set in the starter file. Supported values: `eks`, `aks`, `oke`, `gke`, `ack`, `onpremise`. | `eks` |
| `loadBalancer.type` | Your ingress controller. Supported values: `traefik` (default), `nginx`, `istio`, `kong`, `alb`, `azure-alb`, `nlb`. | `traefik` |
| **Storage** | Object storage **or** a Persistent Volume. See [Step 3](#step-3-configure-storage). | |

All other settings are optional. See the [Configuration reference](#configuration-reference).

> **Security tip:** `values.yaml` can contain passwords, license keys, and storage credentials. Store it securely and do not commit it to source control.

## Step 3: Configure storage

Bold BI stores its application data (`app_data`) in shared storage. Configure **one** of the following options.

| Cluster | Option A: Object storage (recommended) | Option B: File storage |
| --- | --- | --- |
| Amazon EKS | `s3Storage` (Amazon S3) | `persistentVolume.eks` (Amazon EFS) |
| Azure AKS | `azureStorage` (Azure Blob Storage) | `persistentVolume.aks` (Azure Files NFS or SMB) |
| Oracle OKE | `ociStorage` (OCI Object Storage) | `persistentVolume.oke` (OCI File Storage or Block Volume) |
| Google GKE | Not supported | `persistentVolume.gke` (GCP Filestore) |
| Alibaba ACK | Not supported | `persistentVolume.ack` (Alibaba NAS) |
| On-premises | Not supported | `persistentVolume.onpremise` (NFS or RWX volume) |

### Option A: Object storage (EKS, AKS, OKE)

1. Create the bucket or container and its credentials as described in the [Storage Configuration Guide](../docs/storage.md#option-a-object-storage).
2. In `my-values.yaml`, set `enabled: true` in the block for your provider and fill in the values.
3. Leave the `persistentVolume` fields for your provider **empty**. If a PV field has a value, the chart also creates and mounts a Persistent Volume.

Example for Amazon EKS with S3:

```yaml
clusterProvider: eks

persistentVolume:
  eks:
    efsFileSystemId: ''     # Leave empty when using S3

s3Storage:
  enabled: true
  accessKey: "<access-key-id>"
  secretKey: "<secret-access-key>"
  bucketName: "boldbi-appdata"
  region: "us-east-1"
  rootFolderName: "boldbi"
  storageType: 3
```

For Azure Blob Storage and OCI Object Storage examples, see [Apply the object storage settings: Using Helm](../docs/storage.md#using-helm). For a description of every field, see [Storage parameters](#storage-parameters).

### Option B: File storage

1. Create the file share as described in [File storage](docs/pre-requisites.md#file-storage).
2. In `my-values.yaml`, fill in the `persistentVolume` block for your provider. Leave `s3Storage`, `azureStorage`, and `ociStorage` set to `enabled: false`.

Example for Google GKE:

```yaml
clusterProvider: gke

persistentVolume:
  name: bold-fileserver
  capacity: 3Gi
  gke:
    fileShareName: <file_share_name>
    fileShareIp: <file_share_ip_address>
```

For the settings for every provider, see [Persistent volume](docs/configuration.md#persistent-volume).

## Step 4: (Optional) Configure automatic application startup

If you fill in these values, Bold BI creates its database and administrator account automatically on first start. If you leave them empty, you will complete the [application startup](https://help.boldbi.com/embedded-bi/application-startup) in the browser instead.

| Value | Description |
| --- | --- |
| `licenseKeyDetails.licenseKey` | Your Bold BI license key. |
| `rootUserDetails.email` * | Email address of the first administrator. |
| `rootUserDetails.password` * | Password of the first administrator. It must have at least 6 characters, including 1 uppercase letter, 1 lowercase letter, 1 number, and 1 special character. |
| `databaseServerDetails.dbType` * | Database type: `mssql` (SQL Server or Azure SQL Database), `postgresql`, `mysql` (MySQL or MariaDB), or `oracle`. |
| `databaseServerDetails.dbHost` * | Database server name or address. |
| `databaseServerDetails.dbPort` | Database port. Defaults: PostgreSQL `5432`, MySQL `3306`, Oracle `1521`. Not needed for SQL Server. |
| `databaseServerDetails.dbUser` * | Database user name. See [required database permissions](https://help.boldbi.com/embedded-bi/faq/what-are-the-database-permissions-required-to-set-up-bold-bi-embedded/). |
| `databaseServerDetails.dbPassword` * | Database user password. |
| `databaseServerDetails.dbName` | Database name. If empty, Bold BI creates a database named `bold-services`. If you enter a name, the database must already exist. |
| `databaseServerDetails.maintenanceDB` | PostgreSQL only. The maintenance database. Default: `postgres`. |
| `databaseServerDetails.dbAdditionalParameters` | Extra connection string parameters, separated by semicolons (`;`). See the parameter references for [MySQL](https://dev.mysql.com/doc/connector-net/en/connector-net-8-0-connection-options.html), [PostgreSQL](https://www.npgsql.org/doc/connection-string-parameters.html), [SQL Server](https://docs.microsoft.com/en-us/dotnet/api/system.data.sqlclient.sqlconnection.connectionstring), and [Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/19/odpnt/ConnectionConnectionString.html). |
| `databaseServerDetails.dbSchema` | Database schema. Defaults: `dbo` for SQL Server and `public` for PostgreSQL. |

\* Required for automatic startup.

> If these secrets already exist in your cluster, set `existingSecret: true` in the matching block (`rootUserDetails`, `databaseServerDetails`, or `licenseKeyDetails`).

## Step 5: Install Bold BI

```sh
helm install boldbi boldbi/boldbi -f my-values.yaml -n bold-services --create-namespace
```

| Placeholder | Meaning |
| --- | --- |
| `boldbi` | The release name. You will use it for upgrades. |
| `my-values.yaml` | Your values file from Steps 2–4. |
| `bold-services` | The namespace. It must match `namespace` in `values.yaml` (default `bold-services`). |

See [helm install](https://helm.sh/docs/helm/helm_install/) for more options.

## Step 6: Verify the deployment and open Bold BI

1. Watch the pods until every pod shows `Running` and `READY` shows `1/1`. The first start can take several minutes.

   ```sh
   kubectl get pods -n bold-services -w
   ```

2. Open the `appBaseUrl` in a browser.
3. If you skipped Step 4, complete the [application startup](https://help.boldbi.com/embedded-bi/application-startup).
4. If you use object storage, open the bucket or container in your cloud console and confirm that Bold BI files appear in the root folder.

**Troubleshooting**

| Symptom | What to check |
| --- | --- |
| Pods stay in `Init` | `id-web` is not ready yet. Check its logs: `kubectl logs deployment/id-web-deployment -n bold-services`. |
| `id-web` logs show `AccessDenied`, `403`, or `bucket not found` | The object storage credentials, bucket or container name, region, or permissions are incorrect. Fix `my-values.yaml` and run `helm upgrade`. |
| Pods stay in `Pending` | If you use file storage, the Persistent Volume Claim is not bound. Run `kubectl get pvc -n bold-services`. |
| The site does not open | Check that the DNS record points to the ingress address, that `appBaseUrl` matches the URL you open, and that `loadBalancer.type` matches your installed ingress controller. |

## Upgrade

1. Update the Helm repository:

   ```sh
   helm repo update
   ```

2. In the **same** values file that you used for installation, set the new image tag:

   ```yaml
   image:
     repo: syncfusion
     tag: 17.3.14
     pullPolicy: IfNotPresent
   ```

   For the full list of values, see the chart's [values.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/main/helm/boldbi/values.yaml).

3. Run the upgrade:

   ```sh
   helm upgrade boldbi boldbi/boldbi -f my-values.yaml -n bold-services
   ```

You can use the same `helm upgrade` command to apply any other change to `my-values.yaml`.

> **Moving from a Persistent Volume to object storage?** Follow the migration guide for [Amazon S3](../docs/FAQ/how-to-migrate-bold-bi-pv-to-s3-storage.md), [Azure Blob Storage](../docs/FAQ/how-to-migrate-bold-bi-pv-to-azure-blob-storage.md), or [OCI Object Storage](../docs/FAQ/how-to-migrate-bold-bi-pv-to-oci-storage.md). Do not just switch the values, because the existing data must be copied first.

## Uninstall

```sh
helm uninstall boldbi -n bold-services
```

This removes all Kubernetes resources that the chart created. It does **not** delete the data in your object storage bucket, file share, or database.

See [helm uninstall](https://helm.sh/docs/helm/helm_uninstall/) for more options.

## Configuration reference

### General parameters

| Value | Description |
| --- | --- |
| `namespace` | Namespace for Bold BI resources. Default: `bold-services`. |
| `appBaseUrl` * | Application URL, including `http://` or `https://`. To use HTTPS, see [SSL configuration](docs/configuration.md#ssl-configuration). |
| `clusterProvider` | Cluster type: `eks`, `aks`, `oke`, `gke`, `ack`, or `onpremise`. |
| `optionalLibs` | Comma-separated list of optional client libraries to install. Default: `mongodb,mysql,influxdb,snowflake,oracle,google,clickhouse`. See [Client libraries](docs/configuration.md#client-libraries). |
| `persistentVolume` | File storage settings. Not needed when object storage is used. See [Persistent volume](docs/configuration.md#persistent-volume). |
| `s3Storage`, `azureStorage`, `ociStorage` | Object storage settings. See [Storage parameters](#storage-parameters). |
| `loadBalancer` | Ingress controller settings. See [Load balancing](docs/configuration.md#load-balancing). |
| `subApplication` | Set `enabled: true` to host Bold BI under a subpath. Use `subPath` to set it. Default subpath: `boldservices`. |
| `autoscaling` | Autoscaling is enabled by default. See [Auto scaling](docs/configuration.md#auto-scaling). |
| `bingMapWidget` | Enables the Bing Maps widget. See [Bing Map widget](docs/configuration.md#bing-map-widget). |
| `localization.customLocalePath` | Path to a custom localization resource file that contains translated UI text. |
| `customSizePdfExport.enable` | Set to `true` to use a custom page size for A4 PDF export. Default: `false`. |
| `browserTimeZone.enable` | Set to `true` to use the browser time zone. Default: `false`. |
| `useSiteIdentifier.enable` | Default: `true`. Sites are reached at `https://example.com/bi/site/<site_identifier>`. Set to `false` to remove the site identifier; each site then needs its own domain. |
| `queryMetricsInDebugFiles` | Set to `true` to write query metrics to debug files. Default: `false`. |
| `queryMetricsWithQueryInDebugFiles` | Set to `true` to write queries and query metrics to debug files. Default: `false`. |
| `azureApplicationInsights.connectionString` | Connection string for Azure Application Insights, to monitor performance and detect issues. |
| `tolerationEnable`, `tolerations` | Set `tolerationEnable: true` to let pods run on nodes with matching [taints](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/). Each toleration has `key`, `operator` (`Equal` or `Exists`), `value`, and `effect` (`NoSchedule` or `NoExecute`). |
| `nodeAffinityEnable`, `nodeAffinity` | Set `nodeAffinityEnable: true` to run pods only on nodes with matching labels. Each rule has `key`, `operator` (`In` or `NotIn`), and `value`. See [Node affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity). |
| `podAffinityEnable` | Set to `true` to schedule Bold BI pods together on the same nodes. See [Pod affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#inter-pod-affinity-and-anti-affinity). |
| `podAntiAffinityEnable` | Set to `true` to spread Bold BI pods across nodes for higher availability. |
| `upgradeCenter.enabled` | Set to `true` to deploy the Upgrade Center. Default: `false`. See [Upgrade Center parameters](#upgrade-center-parameters). |

\* Required.

### Storage parameters

Configure **one** provider and set its `enabled` value to `true`. Do not change `storageType`.

#### Amazon S3 (`s3Storage`)

| Value | Description |
| --- | --- |
| `s3Storage.enabled` | Set to `true` to use Amazon S3. |
| `s3Storage.accessKey` | IAM access key ID. |
| `s3Storage.secretKey` | IAM secret access key. |
| `s3Storage.bucketName` | S3 bucket name. |
| `s3Storage.region` | Bucket region, for example `us-east-1`. |
| `s3Storage.rootFolderName` | Folder in the bucket where Bold BI stores its data, for example `boldbi`. |
| `s3Storage.storageType` | Fixed value `3`. |

#### Azure Blob Storage (`azureStorage`)

| Value | Description |
| --- | --- |
| `azureStorage.enabled` | Set to `true` to use Azure Blob Storage. |
| `azureStorage.accountName` | Storage account name. |
| `azureStorage.accessKey` | Storage account access key. |
| `azureStorage.containerName` | Blob container name. |
| `azureStorage.connectionType` | Authentication method, for example `default` (account name and key) or `managedidentity`. |
| `azureStorage.storageUri` | Blob service endpoint, for example `https://<account>.blob.core.windows.net`. Required for managed identity. |
| `azureStorage.storageType` | Fixed value `1`. |

#### OCI Object Storage (`ociStorage`)

| Value | Description |
| --- | --- |
| `ociStorage.enabled` | Set to `true` to use OCI Object Storage. |
| `ociStorage.accessKey` | Customer Secret Key access key. |
| `ociStorage.secretKey` | Customer Secret Key secret. |
| `ociStorage.bucketName` | Bucket name. |
| `ociStorage.namespace` | Object Storage namespace of your tenancy. |
| `ociStorage.region` | Bucket region, for example `us-ashburn-1`. |
| `ociStorage.rootFolderName` | Folder in the bucket where Bold BI stores its data, for example `boldbi`. |
| `ociStorage.storageType` | Fixed value `4`. |

For step-by-step instructions to create the bucket and credentials, see the [Storage Configuration Guide](../docs/storage.md).

### Branding parameters

These values are optional. If they are not set, the default Bold BI branding is used.

| Value | Description |
| --- | --- |
| `brandingDetails.mainLogo` | Header logo. Preferred size: 40 × 40 pixels. |
| `brandingDetails.loginLogo` | Login page logo. Preferred size: 200 × 40 pixels. |
| `brandingDetails.emailLogo` | Email logo. Preferred size: 200 × 40 pixels. |
| `brandingDetails.favicon` | Favicon. Preferred size: 40 × 40 pixels. |
| `brandingDetails.footerLogo` | "Powered by" logo. Preferred size: 100 × 25 pixels. |
| `brandingDetails.siteName` | Organization name. Default: **Bold BI Enterprise Dashboards**. |
| `brandingDetails.siteIdentifier` | Site identifier that appears in the application URL. Default: `site1`. |

Enter each logo as a URL (for example `https://example.com/loginlogo.png`) in PNG, SVG, JPG, or JPEG format. To use custom branding, set **all** logo values; if any logo is missing, the default logos are used.

### Upgrade Center parameters

| Value | Description |
| --- | --- |
| `upgradeCenter.enabled` | Set to `true` to deploy the Upgrade Center. Default: `false`. |
| `upgradeCenter.resources.requests.cpu` | CPU request. Default: `250m`. |
| `upgradeCenter.resources.requests.memory` | Memory request. Default: `512Mi`. |
| `upgradeCenter.resources.limits.cpu` | CPU limit. Default: `1`. |
| `upgradeCenter.resources.limits.memory` | Memory limit. Default: `1536Mi`. |
| `upgradeCenter.secret.adminUsername` | Administrator user name for the Upgrade Center. Optional if `rootUserDetails.email` is set. |
| `upgradeCenter.secret.adminPassword` | Administrator password for the Upgrade Center. Optional if `rootUserDetails.password` is set. |

> **StorageClass requirement:** The Upgrade Center creates a temporary volume for validation. The cluster must have a working default StorageClass with its CSI driver installed; otherwise the validation pod stays in `Pending`. This applies even when Bold BI itself uses object storage.

For all options, see the [Upgrade Center configuration guide](../docs/upgrade-center-deployment.md#deploy-upgrade-center-using-helm).

#### Open the Upgrade Center

When `upgradeCenter.enabled` is `true`, open `https://<your-domain>/upgrade-center` and sign in with the root administrator account.

To remove the Upgrade Center, set `upgradeCenter.enabled: false` and run `helm upgrade` again.

## Application startup

After deployment, open Bold BI in the browser and complete the [application startup](https://help.boldbi.com/embedded-bi/application-startup) if it was not configured automatically.
