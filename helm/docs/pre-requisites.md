# Deployment Prerequisites

Complete these steps before you deploy Bold BI. Each section has instructions for every supported Kubernetes provider, so you only need to follow the ones for your provider.

* [Storage](#storage)
  * [Object storage (recommended for EKS, AKS, and OKE)](#object-storage)
  * [File storage](#file-storage)
* [Create and connect to a cluster](#create-and-connect-to-a-cluster)
* [Load balancing](#load-balancing)
* [Get ingress IP](#get-ingress-ip)

> **Network and region recommendation:** Create the Kubernetes cluster, the database server, and the storage in the **same region** and, where possible, the **same network (VPC/VNet)** for the best performance and the lowest cost.

## Storage

Bold BI needs shared storage for its application data (`app_data`). Choose **one** of the following:

| Cluster | Recommended | Alternative |
| --- | --- | --- |
| Amazon EKS | Amazon S3 (object storage) | Amazon EFS (file storage) |
| Azure AKS | Azure Blob Storage (object storage) | Azure Files NFS or SMB (file storage) |
| Oracle OKE | OCI Object Storage (object storage) | OCI File Storage (file storage) |
| Google GKE | GCP Filestore (file storage) | — |
| Alibaba ACK | Alibaba File Storage (NAS) | — |
| On-premises | NFS or any RWX-capable CSI driver | — |

### Object storage

Object storage is the **recommended** option for new deployments on **Amazon EKS**, **Azure AKS**, and **Oracle OKE**. It removes the need for a ReadWriteMany (RWX) file share and a Persistent Volume.

To create the bucket or container and the credentials, follow the [Storage Configuration Guide](../../docs/storage.md#option-a-object-storage).

### File storage

Use file storage on **GKE**, **ACK**, and **on-premises** clusters, or on EKS, AKS, and OKE when you do not use object storage. The storage must support the **ReadWriteMany (RWX)** access mode and should have at least **10 GB** of space.

#### GKE file storage

1. [Create a Filestore instance](https://console.cloud.google.com/filestore) in the same region and VPC network as your GKE cluster.
2. Note the **File share name** and the **IP address** of the instance.

   ![File Share details](images/gke_file_share_details.png)

#### EKS file storage

> Use Amazon EFS only if you are **not** using Amazon S3.

1. Install the Amazon EFS CSI driver in your cluster and create an EFS file system. See [Amazon EFS CSI driver](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html).
2. Note the **File system ID**.

   ![AWS EFS](images/aws-efs.png)

#### AKS file storage

> Use Azure Files only if you are **not** using Azure Blob Storage.

**NFS** is the preferred file share type on AKS. Bold BI containers run on Linux, and NFS offers better compatibility and performance than SMB. SMB file shares are still supported.

##### NFS (preferred)

1. Create an NFS file share in a **premium** (FileStorage) storage account. The storage account must be in the **same subscription** as the AKS cluster.
2. Note the **storage account name**, **file share name**, and **resource group**.
3. Note the **hostname** from the file share properties.

   ![File Share details](images/nfs-hostname.png)

##### SMB

1. Create a file share in your storage account and note the **file share name**.
2. Encode the **storage account name** and the **storage account key** in Base64.

   Linux or macOS:

   ```sh
   echo -n "<plain-text>" | base64
   ```

   Windows PowerShell:

   ```powershell
   [System.Convert]::ToBase64String([System.Text.Encoding]::UTF8.GetBytes("<plain-text>"))
   ```

   ![File Share details](images/aks-file-storage.png)

#### OKE file storage

> Use OCI File Storage only if you are **not** using OCI Object Storage.

1. Create a file system, mount target, and export. See [Creating a File System, Mount Target, and Export](https://docs.oracle.com/en-us/iaas/compute-cloud-at-customer/topics/file/creating-a-file-system-mount-target-and-export.htm).
2. Note the **File System OCID**, the **Mount Target IP address**, and the **Export path**.

   ![OKE Filesystem](images/oke_filesystem.png)

#### ACK file storage

1. Create a NAS file system. See [Create a NAS file system](https://www.alibabacloud.com/help/en/nas/latest/create-a-nas-file-system).
2. Open the file system and select the cube icon to view the mount target. Note the **mount target hostname**.

   ![NAS-Mount-Target](images/Nas-mount-target.png)

## Create and connect to a cluster

Create a cluster that meets the [node requirements](../../README.md#prerequisites) (Kubernetes 1.29 or later, at least 2 nodes with 2 cores, 8 GB RAM, and 20 GB disk each), and then connect `kubectl` to it.

| Provider | Create the cluster | Connect to the cluster |
| --- | --- | --- |
| Amazon EKS | [Get started with Amazon EKS](https://docs.aws.amazon.com/eks/latest/userguide/getting-started.html) and add a [node group](https://docs.aws.amazon.com/eks/latest/userguide/eks-compute.html) | [Connect to an EKS cluster](https://aws.amazon.com/premiumsupport/knowledge-center/eks-cluster-connection/) |
| Azure AKS | [Create an AKS cluster](https://learn.microsoft.com/azure/aks/learn/quick-kubernetes-deploy-portal) | [Connect to the cluster](https://learn.microsoft.com/azure/aks/learn/quick-kubernetes-deploy-portal#connect-to-the-cluster) |
| Oracle OKE | [Create an OKE cluster](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/create-cluster.htm) | [Set up cluster access](https://docs.oracle.com/en-us/iaas/Content/ContEng/Tasks/contengdownloadkubeconfigfile.htm) |
| Google GKE | [Create a GKE cluster](https://console.cloud.google.com/kubernetes) | [GKE quickstart](https://cloud.google.com/kubernetes-engine/docs/quickstart) |
| Alibaba ACK | [Create an ACK managed cluster](https://www.alibabacloud.com/help/en/container-service-for-kubernetes/latest/create-an-ack-managed-cluster) | [Connect to ACK clusters using kubectl](https://www.alibabacloud.com/help/en/container-service-for-kubernetes/latest/connect-to-ack-clusters-by-using-kubectl) |

Confirm that `kubectl` is connected and that the nodes are ready:

```sh
kubectl get nodes
```

### ACK cluster

For an end-to-end Alibaba Cloud deployment, see [How to deploy Bold BI in an ACK cluster](../../docs/FAQ/how-to-deploy-bold-bi-in-an-ack-cluster.md).

## Load balancing

Bold BI supports **NGINX**, **Istio**, **Kong**, and **Traefik** as ingress controllers. NGINX is used by default. On AWS and Azure, you can also use an Application Load Balancer (ALB); see the [FAQ](../../README.md#faq).

> **Note:** The Kubernetes Ingress NGINX Controller project is retired as of **March 2026**. It no longer receives releases, security patches, or bug fixes. For new deployments, consider **Traefik** or **Istio**. For details, see the [Kubernetes blog announcement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement).

### Ingress-NGINX

#### Install with kubectl

Run the command for your cluster:

| Cluster | Command |
| --- | --- |
| GKE, AKS, on-premises | `kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.3/deploy/static/provider/cloud/deploy.yaml` |
| EKS | `kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.3/deploy/static/provider/aws/deploy.yaml` |
| OKE | `kubectl apply -f https://raw.githubusercontent.com/boldbi/boldbi-server-in-kubernetes/main/deploy/nginx-deploy.yaml` |

Then set **allow-snippet-annotations** to `true`:

```sh
# Linux / macOS
kubectl patch configmap ingress-nginx-controller -n ingress-nginx -p '{"data":{"allow-snippet-annotations":"true"}}' --type=strategic
```

```powershell
# Windows PowerShell
kubectl patch configmap ingress-nginx-controller -n ingress-nginx -p '{\"data\":{\"allow-snippet-annotations\":\"true\"}}' --type=strategic
```

#### Install with Helm

```sh
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx --version 4.11.3 --namespace ingress-nginx --create-namespace --set controller.service.externalTrafficPolicy=Local --set controller.config.allow-snippet-annotations="true"
```

### Istio ingress gateway

Install Istio by following the [Istio installation guide](https://istio.io/latest/docs/setup/install/) or the guide for your provider:

| Cluster | Guide |
| --- | --- |
| GKE | [Installing Istio on GKE](https://cloud.google.com/istio/docs/istio-on-gke/installing) |
| EKS | [Getting started with Istio on EKS](https://aws.amazon.com/blogs/opensource/getting-started-istio-eks/) |
| AKS | [Istio-based service mesh add-on for AKS](https://learn.microsoft.com/azure/aks/istio-about) |
| On-premises | [Istio platform setup](https://istio.io/latest/docs/setup/platform-setup/) |

### Traefik

```sh
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm install traefik traefik/traefik --namespace traefik --create-namespace
```

### Get ingress IP

Run the command for your ingress controller:

```sh
# NGINX
kubectl get service/ingress-nginx-controller -n ingress-nginx

# Istio
kubectl get service/istio-ingressgateway -n istio-system

# Traefik
kubectl get service/traefik -n traefik
```

Note the `EXTERNAL-IP` value. If you have a domain name, create a DNS record that points to this address. If you do not have a domain name, you can open Bold BI with this IP address.
