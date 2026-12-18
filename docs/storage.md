# Storage Configuration for Bold BI on Kubernetes

Bold BI runs as several containers (Identity, UMS, BI Web, BI API, BI Jobs, Data Service, ETL, AI, and MCP). All of these containers read and write the same application data (`app_data`), which includes configuration files, private keys, data sources, dashboards, uploaded files, and cache.

Because the containers can run on different nodes, the application data must be kept in **shared storage** that every container can reach. Bold BI supports two kinds of shared storage:

| Storage type | What it is | When to use it |
| --- | --- | --- |
| **Object storage** (recommended) | A cloud storage bucket or container, such as Amazon S3, Azure Blob Storage, or OCI Object Storage. | New deployments on **Amazon EKS**, **Azure AKS**, and **Oracle OKE**. |
| **File storage** | A ReadWriteMany (RWX) network file share mounted into the pods as a Persistent Volume (PV). | **Google GKE**, **Alibaba ACK**, and **on-premises** clusters, or when you cannot use object storage on AWS, Azure, or Oracle. |

> **Important:** Choose **one** storage type for each Bold BI deployment. Do not configure object storage and a Persistent Volume together for a new deployment.

---

## Contents

* [Choose a storage option](#choose-a-storage-option)
* [Why object storage is recommended](#why-object-storage-is-recommended)
* [Network and region recommendation](#network-and-region-recommendation)
* [Option A: Object storage](#option-a-object-storage)
  * [Amazon S3 (EKS)](#amazon-s3-eks)
  * [Azure Blob Storage (AKS)](#azure-blob-storage-aks)
  * [OCI Object Storage (OKE)](#oci-object-storage-oke)
  * [Apply the object storage settings](#apply-the-object-storage-settings)
* [Option B: File storage](#option-b-file-storage)
* [Move an existing deployment to object storage](#move-an-existing-deployment-to-object-storage)

---

## Choose a storage option

| Kubernetes provider | Recommended storage | Alternative storage |
| --- | --- | --- |
| Amazon Elastic Kubernetes Service (EKS) | **Amazon S3** | Amazon Elastic File System (EFS) |
| Microsoft Azure Kubernetes Service (AKS) | **Azure Blob Storage** | Azure Files: NFS (preferred) or SMB |
| Oracle Kubernetes Engine (OKE) | **OCI Object Storage** | OCI File Storage or OCI Block Volume |
| Google Kubernetes Engine (GKE) | GCP Filestore | Object storage is not supported |
| Alibaba Cloud Kubernetes (ACK) | Alibaba File Storage (NAS) | Object storage is not supported |
| On-premises cluster | NFS or any RWX-capable CSI driver | Object storage is not supported |

## Why object storage is recommended

* **No file share to manage.** You do not need to install a CSI driver or create an RWX file system, PersistentVolume, StorageClass, or PersistentVolumeClaim.
* **Fewer moving parts.** Pods do not mount a volume, so they can be scheduled on any node without volume-attachment delays or mount errors.
* **Durable and scalable.** Object storage grows with your data and is replicated by the cloud provider.
* **Simpler upgrades and recovery.** The application data stays in the bucket, independent of the cluster.

## Network and region recommendation

For the best performance and the lowest cost, create the **Kubernetes cluster**, the **database server**, and the **object or file storage** in the **same region** and, where possible, the **same network (VPC/VNet)**. This reduces latency between the application, the database, and the storage, and it avoids cross-region data transfer charges.

---

## Option A: Object storage

### Requirements

* **One** bucket (AWS, Oracle) or container (Azure) for Bold BI. Do not share it with other applications.
* At least **10 GB** of free space.
* Credentials that let Bold BI **list, read, write, and delete** objects in that bucket or container.
* The bucket must be **private**. Bold BI does not need public access.

Complete the section for your cloud provider below. Note the values in the **Value to collect** table; you will enter them in the deployment files later.

### Amazon S3 (EKS)

1. **Create an S3 bucket** in the same region as your EKS cluster. Keep **Block all public access** turned on.
   See [Creating a bucket](https://docs.aws.amazon.com/AmazonS3/latest/userguide/create-bucket-overview.html).

2. **Create an IAM user and access key** for Bold BI.
   See [Managing access keys for IAM users](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_access-keys.html).

3. **Grant the IAM user access to the bucket.** The following policy gives access to the Bold BI bucket only. Replace `<bucket-name>` with your bucket name.

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": ["s3:ListBucket", "s3:GetBucketLocation"],
         "Resource": "arn:aws:s3:::<bucket-name>"
       },
       {
         "Effect": "Allow",
         "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
         "Resource": "arn:aws:s3:::<bucket-name>/*"
       }
     ]
   }
   ```

4. **Collect the following values:**

   | Value to collect | Example | Helm key | kubectl Secret key (`aws_s3_storage_secret.yaml`) |
   | --- | --- | --- | --- |
   | Access key ID | `AKIA...` | `s3Storage.accessKey` | `BOLD_SERVICES_AWS_ACCESS_KEY_ID` |
   | Secret access key | `wJalr...` | `s3Storage.secretKey` | `BOLD_SERVICES_AWS_SECRET_ACCESS_KEY` |
   | Bucket name | `boldbi-appdata` | `s3Storage.bucketName` | `BOLD_SERVICES_AMAZON_BUCKET_NAME` |
   | Region | `us-east-1` | `s3Storage.region` | `BOLD_SERVICES_AWS_REGION` |
   | Root folder name | `boldbi` | `s3Storage.rootFolderName` | `BOLD_SERVICES_AMAZON_ROOTFOLDER_NAME` |
   | Storage type | `3` (do not change) | `s3Storage.storageType` | `BOLD_SERVICES_STORAGETYPE` |

   The **root folder name** is the folder inside the bucket where Bold BI stores its data. Bold BI creates it if it does not exist.

### Azure Blob Storage (AKS)

1. **Create a storage account** (Standard, StorageV2) in the same region as your AKS cluster.
   See [Create a storage account](https://learn.microsoft.com/azure/storage/common/storage-account-create).

2. **Create a blob container** in the storage account. Set the anonymous access level to **Private**.
   See [Create a container](https://learn.microsoft.com/azure/storage/blobs/storage-quickstart-blobs-portal#create-a-container).

3. **Copy an access key.** In the storage account, open **Security + networking** > **Access keys** and copy **key1**.

4. **Collect the following values:**

   | Value to collect | Example | Helm key | kubectl Secret key (`azure_blob_storage_secret.yaml`) |
   | --- | --- | --- | --- |
   | Storage account name | `boldbistorage` | `azureStorage.accountName` | `BOLD_SERVICES_AZUREBLOB_ACCOUNT_NAME` |
   | Access key | `xxxx==` | `azureStorage.accessKey` | `BOLD_SERVICES_AZUREBLOB_ACCESSKEY` |
   | Container name | `boldbi-appdata` | `azureStorage.containerName` | `BOLD_SERVICES_AZUREBLOB_CONTAINER_NAME` |
   | Connection type | `default` | `azureStorage.connectionType` | `BOLD_SERVICES_AZUREBLOB_CONNECTION_TYPE` |
   | Storage URI | `https://boldbistorage.blob.core.windows.net` | `azureStorage.storageUri` | `BOLD_SERVICES_AZUREBLOB_STORAGE_URI` |
   | Storage type | `1` (do not change) | `azureStorage.storageType` | `BOLD_SERVICES_STORAGETYPE` |

   * **Connection type** selects how Bold BI authenticates: `default` uses the account name and access key, and `managedidentity` uses an Azure managed identity.
   * **Storage URI** is the Blob service endpoint of the storage account. It is shown in the storage account under **Settings** > **Endpoints**. It is required for managed identity authentication.

### OCI Object Storage (OKE)

Bold BI connects to OCI Object Storage through its Amazon S3 Compatibility API, so it uses a **Customer Secret Key** (an access key and secret key pair).

1. **Create a bucket** in the same region as your OKE cluster. Keep the visibility **Private**.
   See [Creating a bucket](https://docs.oracle.com/en-us/iaas/Content/Object/Tasks/managingbuckets_topic-To_create_a_bucket.htm).

2. **Create a Customer Secret Key** for the user that Bold BI will use. Copy the **secret key** immediately; it is shown only once. The **access key** is shown in the key list.
   See [Working with Customer Secret Keys](https://docs.oracle.com/en-us/iaas/Content/Identity/Tasks/managingcredentials.htm#create-secret-key).

3. **Make sure the user can manage objects in the bucket**, for example with this IAM policy:

   ```text
   Allow group <group-name> to manage objects in compartment <compartment-name> where target.bucket.name='<bucket-name>'
   Allow group <group-name> to read buckets in compartment <compartment-name>
   ```

4. **Find your Object Storage namespace.** It is shown on the bucket details page and under **Tenancy details**.

5. **Collect the following values:**

   | Value to collect | Example | Helm key | kubectl Secret key (`oci_storage_secret.yaml`) |
   | --- | --- | --- | --- |
   | Access key | `0a1b2c...` | `ociStorage.accessKey` | `BOLD_SERVICES_OCI_ACCESS_KEY` |
   | Secret key | `Xy12...` | `ociStorage.secretKey` | `BOLD_SERVICES_OCI_SECRET_KEY` |
   | Bucket name | `boldbi-appdata` | `ociStorage.bucketName` | `BOLD_SERVICES_OCI_BUCKET_NAME` |
   | Object Storage namespace | `axaxnpcrorw5` | `ociStorage.namespace` | `BOLD_SERVICES_OCI_NAME_SPACE` |
   | Region | `us-ashburn-1` | `ociStorage.region` | `BOLD_SERVICES_OCI_REGION` |
   | Root folder name | `boldbi` | `ociStorage.rootFolderName` | `BOLD_SERVICES_OCI_ROOTFOLDER_NAME` |
   | Storage type | `4` (do not change) | `ociStorage.storageType` | `BOLD_SERVICES_STORAGETYPE` |

### Apply the object storage settings

#### Using kubectl

1. Download the storage Secret file for your provider and fill in the values you collected:

   | Provider | Secret file |
   | --- | --- |
   | Amazon S3 | [aws_s3_storage_secret.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/aws_s3_storage_secret.yaml) |
   | Azure Blob Storage | [azure_blob_storage_secret.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/azure_blob_storage_secret.yaml) |
   | OCI Object Storage | [oci_storage_secret.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/oci_storage_secret.yaml) |

   Example for Amazon S3:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: aws-s3-storage-secret
     namespace: bold-services
   type: Opaque
   stringData:
     BOLD_SERVICES_AWS_ACCESS_KEY_ID: "<access-key-id>"
     BOLD_SERVICES_AWS_SECRET_ACCESS_KEY: "<secret-access-key>"
     BOLD_SERVICES_AMAZON_BUCKET_NAME: "boldbi-appdata"
     BOLD_SERVICES_AWS_REGION: "us-east-1"
     BOLD_SERVICES_AMAZON_ROOTFOLDER_NAME: "boldbi"
     BOLD_SERVICES_STORAGETYPE: "3"
   ```

2. Use [deployment_without_pv.yaml](https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/v17.3.14/deploy/deployment_without_pv.yaml) instead of `deployment.yaml`, and **do not** apply a `pvclaim_*.yaml` file. This manifest does not mount a volume and reads the storage settings from your Secret.

3. Apply **only one** storage Secret: the one for your provider. The deployment references all three as optional, so the others can be left out.

The provider guides ([EKS](amazon-eks.md), [AKS](microsoft-aks.md), [OKE](oracle-oke.md)) show where these steps fit in the full deployment.

#### Using Helm

Start from the `values.yaml` file for your provider (see [Deploy Bold BI using Helm](../helm/README.md#step-2-prepare-your-valuesyaml)). In it:

1. Set `enabled: true` in the block for your provider (`s3Storage`, `azureStorage`, or `ociStorage`) and fill in the values you collected.
2. Leave every `persistentVolume` field for your provider **empty** (for example `efsFileSystemId: ''`, `fileShareName: ''`, or `volumeHandle: ''`). If a PV field has a value, Helm also creates and mounts a Persistent Volume.

Example for Amazon EKS:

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

Example for Azure AKS:

```yaml
clusterProvider: aks

persistentVolume:
  aks:
    nfs:
      fileShareName: ''     # Leave empty when using Blob Storage
    fileShareName: ''       # Leave empty when using Blob Storage

azureStorage:
  enabled: true
  accountName: "boldbistorage"
  accessKey: "<access-key>"
  containerName: "boldbi-appdata"
  connectionType: "default"
  storageUri: "https://boldbistorage.blob.core.windows.net"
  storageType: 1
```

Example for Oracle OKE:

```yaml
clusterProvider: oke

persistentVolume:
  oke:
    volumeHandle: ''        # Leave empty when using OCI Object Storage
    blockVolume:
      blockVolumeEnable: false

ociStorage:
  enabled: true
  accessKey: "<access-key>"
  secretKey: "<secret-key>"
  bucketName: "boldbi-appdata"
  namespace: "<object-storage-namespace>"
  region: "us-ashburn-1"
  rootFolderName: "boldbi"
  storageType: 4
```

> **Security tip:** `values.yaml` now contains storage credentials. Store it securely and do not commit it to source control.

#### Verify object storage

After the pods are running:

1. Open Bold BI in the browser and complete the [application startup](https://help.boldbi.com/embedded-bi/application-startup).
2. Open your bucket or container in the cloud console. A folder with your **root folder name** should now contain Bold BI files, such as the `configuration` folder.

If the pods do not start, check the logs of the `id-web` pod. Errors such as `AccessDenied`, `403`, or `bucket not found` mean the credentials, bucket name, region, or permissions are incorrect:

```sh
kubectl logs deployment/id-web-deployment -n bold-services
```

---

## Option B: File storage

Use file storage on GKE, ACK, and on-premises clusters, or when you cannot use object storage on AWS, Azure, or Oracle. The storage must support the **ReadWriteMany (RWX)** access mode and should have at least **10 GB** of space.

| Provider | Supported file storage | Setup instructions |
| --- | --- | --- |
| Google GKE | GCP Filestore | [GKE file storage](pre-requisites.md#gke-file-storage) |
| Alibaba ACK | Alibaba File Storage (NAS) | [ACK file storage](pre-requisites.md#ack-file-storage) |
| On-premises | NFS or any RWX-capable CSI driver | [Persistent volume configuration](configuration.md#persistent-volume) |
| Amazon EKS | Amazon EFS | [EKS file storage](pre-requisites.md#eks-file-storage) |
| Azure AKS | Azure Files: NFS (preferred) or SMB | [AKS file storage](pre-requisites.md#aks-file-storage) |
| Oracle OKE | OCI File Storage | [OKE file storage](pre-requisites.md#oke-file-storage) |

---

## Move an existing deployment to object storage

If Bold BI already runs on a Persistent Volume, you can move the application data to object storage with the built-in migration utility:

* [Migrate from a Persistent Volume to Amazon S3](FAQ/how-to-migrate-bold-bi-pv-to-s3-storage.md)
* [Migrate from a Persistent Volume to Azure Blob Storage](FAQ/how-to-migrate-bold-bi-pv-to-azure-blob-storage.md)
* [Migrate from a Persistent Volume to OCI Object Storage](FAQ/how-to-migrate-bold-bi-pv-to-oci-storage.md)
