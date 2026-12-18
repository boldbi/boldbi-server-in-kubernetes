<!-- markdownlint-disable MD033 -->
<!-- markdownlint-disable MD041 -->
<a href="https://www.boldbi.com?utm_source=github&utm_medium=backlinks">
  <img
  src="https://cdn.boldbi.com/DevOps/boldbi-logo.svg"
  alt="boldbi"
  width="400"/>
</a>
</br></br>

[![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/boldbi/boldbi-server-in-kubernetes?sort=semver)](https://github.com/boldbi/boldbi-server-in-kubernetes/releases/latest)
[![Documentation](https://img.shields.io/badge/docs-help.boldbi.com-blue.svg)](https://help.boldbi.com/embedded-bi?utm_source=github&utm_medium=backlinks)
[![File Issues](https://img.shields.io/badge/file_issues-boldbi_support-blue.svg)](https://www.boldbi.com/support?utm_source=github&utm_medium=backlinks)

# What is Bold BI

Bold BI is a business intelligence platform for creating, managing, and sharing interactive dashboards. It includes a dashboard designer, and its embedding options let you put analytics directly inside your own applications.

# Bold BI on Kubernetes

This repository contains the manifests, Helm charts, and guides for deploying Bold BI on a Kubernetes cluster.

## Prerequisites

The following are required to run Bold BI on Kubernetes.

| Requirement | Details |
| --- | --- |
| **Kubernetes cluster** | Kubernetes **1.29 or later** on one of: Amazon Elastic Kubernetes Service (EKS), Google Kubernetes Engine (GKE), Microsoft Azure Kubernetes Service (AKS), Alibaba Cloud Kubernetes (ACK), Oracle Kubernetes Engine (OKE), or an on-premises cluster. |
| **Command-line tools** | [kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl) (required), plus the CLI for your cloud: AWS CLI, Azure CLI, Google Cloud CLI, Oracle Cloud CLI, or Alibaba Cloud CLI. |
| **Package manager** | [Helm](https://helm.sh/docs/intro/install/) (required for Helm-based deployment). |
| **Load balancer** | Network Load Balancer with an ingress controller (Traefik, NGINX, or Istio), or an Application Load Balancer (ALB). |
| **Nodes** | Ubuntu OS, at least **2 nodes**, each with **2 CPU cores, 8 GB RAM, and 20 GB disk**. |
| **Storage** | Object storage (recommended for AWS, Azure, and Oracle) **or** ReadWriteMany (RWX) file storage. See [Storage](#storage) below. |
| **Database** | PostgreSQL 13.0+, Microsoft SQL Server 2016+, MySQL 8.0+, or Oracle Database 19c+. |
| **Web browser** | Microsoft Edge, Mozilla Firefox, or Google Chrome. |

### Storage

Bold BI keeps all of its application data (`app_data`): configuration, data sources, dashboards, uploaded files, cache, and so on. Every Bold BI container must be able to reach this data, so it is kept in shared storage. Choose **one** of the following options.

#### Object storage (recommended for AWS, Azure, and Oracle)

* Stores all Bold BI `app_data` files in a single bucket or container. **10 GB or more** of free space is recommended.
* Removes the need for a ReadWriteMany (RWX) file share, CSI driver, and Persistent Volume. This is the **recommended option for new deployments on AWS, Azure, and Oracle**.
* Supported providers:

  | Cluster | Object storage |
  | --- | --- |
  | Amazon EKS | **Amazon S3** bucket |
  | Azure AKS | **Azure Blob Storage** container |
  | Oracle OKE | **OCI Object Storage** bucket |

* Object storage is **not currently supported** on GKE, ACK, or on-premises clusters. These clusters must use file storage.

#### File storage (required for GKE, ACK, and on-premises; optional for AWS, Azure, and Oracle)

* **10 GB or more** of storage that supports the **ReadWriteMany (RWX)** access mode.
* Supported providers:

  | Cluster | File storage |
  | --- | --- |
  | Google GKE | GCP Filestore |
  | Alibaba ACK | Alibaba File Storage (NAS) |
  | On-premises | NFS or any RWX-capable CSI driver |
  | Amazon EKS | Amazon EFS (only if S3 is not used) |
  | Azure AKS | Azure Files, NFS (only if Blob Storage is not used) |
  | Oracle OKE | OCI File Storage (only if OCI Object Storage is not used) |

For step-by-step instructions, see the [Storage Configuration Guide](docs/storage.md).

> **Network and region recommendation:** For the best performance and the lowest latency, create the Kubernetes cluster, the database server, and the object or file storage in the **same region** and within the **same network (VPC/VNet)**. This minimizes cross-region and cross-network data transfer costs and reduces latency between the application, the database, and the storage.

## Deployment methods

Bold BI can be deployed with **Helm** (recommended) or with **kubectl**.

| Method | Best for | Guide |
| --- | --- | --- |
| **Helm** (recommended) | Most deployments. One `values.yaml` file holds all of your settings, and upgrades are a single command. | [Deploy Bold BI using Helm](helm/README.md) |
| **Helm: Bold BI and Bold Reports** | Running Bold BI and Bold Reports together in the same cluster. | [Common deployment using Helm](helm/bold-common/README.md) |
| **kubectl** | Teams that prefer to manage plain Kubernetes manifests. | [Deploy Bold BI using kubectl](docs/index.md) |

### Typical deployment flow

1. **Prepare the infrastructure.** Create the Kubernetes cluster, the database, and the storage (object storage or file storage) in the same region.
2. **Install an ingress controller** (Traefik, NGINX, or Istio) or configure an ALB.
3. **Configure Bold BI.** Enter your application URL, storage, and (optionally) database and license details in `values.yaml` or the manifests.
4. **Deploy** with `helm install` or `kubectl apply`.
5. **Open Bold BI** in the browser and complete the [application startup](https://help.boldbi.com/embedded-bi/application-startup).

## FAQ

**Deployment**

* [How do I deploy Bold BI automatically in a Kubernetes cluster?](docs/bold-bi-auto-deployment.md)
* [How do I deploy Bold BI on EKS using an Application Load Balancer (ALB)?](docs/FAQ/how-to-deploy-bold-bi-in-eks-using-application-load-balancer.md)
* [How do I deploy Bold BI on EKS using a Network Load Balancer (NLB) with an SSL certificate from AWS Certificate Manager (ACM)?](docs/FAQ/how-deploy-bold-bi-in-eks-using-network-load-balancer-with-ssl-certificate-from-acm.md)
* [How do I deploy Bold BI on AKS with the Azure Application Gateway for Containers (ALB)?](docs/FAQ/how-to-deploy-bold-bi-on-aks-with-azure-alb-gateway.md)
* [How do I deploy Bold BI on Alibaba Cloud Kubernetes (ACK)?](docs/FAQ/how-to-deploy-bold-bi-in-an-ack-cluster.md)
* [How do I deploy Bold BI and Bold Reports together on Alibaba Cloud Kubernetes (ACK)?](docs/FAQ/how-to-deploy-bold-bi-and-bold-reports-in-an-ack-cluster.md)

**SSL**

* [How do I configure SSL manually using cert-manager?](docs/FAQ/how-to-manually-configure-ssl-using-cert-manager-in-bold-bi-kubernetes-deployment.md)

**Storage**

* [Which storage should I use, and how do I set it up?](docs/storage.md)
* [How do I migrate from a Persistent Volume to Amazon S3?](docs/FAQ/how-to-migrate-bold-bi-pv-to-s3-storage.md)
* [How do I migrate from a Persistent Volume to Azure Blob Storage?](docs/FAQ/how-to-migrate-bold-bi-pv-to-azure-blob-storage.md)
* [How do I migrate from a Persistent Volume to OCI Object Storage?](docs/FAQ/how-to-migrate-bold-bi-pv-to-oci-storage.md)
* [How do I migrate from an Azure SMB file share to an NFS file share?](docs/FAQ/how-to-migrate-app_data-from-azure-smb-fileshare-to-nfs-fileshare.md)

**Upgrade**

* [How do I upgrade Bold BI using kubectl?](docs/upgrade.md)
* [How do I upgrade Bold BI using Helm?](helm/README.md#upgrade)
* [How do I enable the Upgrade Center?](docs/upgrade-center-deployment.md)

# License

[https://www.boldbi.com/terms-of-use#embedded](<https://www.boldbi.com/terms-of-use#embedded?utm_source=github&utm_medium=backlinks>)</br>

The images are provided for your convenience and may contain other software that is licensed differently (Linux system, Bash, etc. from the base distribution, along with any direct or indirect dependencies of the Bold BI platform).

These pre-built images are provided for convenience and include all optional and additional libraries by default. These libraries may be subject to different licenses than the Bold BI product.

If you want to install Bold BI from scratch and precisely control which optional libraries are installed, please download the stand-alone product from boldbi.com. If you have any questions, please contact the Bold BI team ([https://www.boldbi.com/support](<https://www.boldbi.com/support?utm_source=github&utm_medium=backlinks>)).

It is the image user's responsibility to ensure that any use of this image complies with any relevant licenses for all software contained within.
