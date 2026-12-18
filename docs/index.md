# Deploy Bold BI using kubectl

This guide explains how to deploy [Bold BI](https://www.boldbi.com/) on a Kubernetes cluster with plain Kubernetes manifests and `kubectl`.

> **Prefer Helm?** Helm keeps all of your settings in a single `values.yaml` file and makes upgrades easier. See [Deploy Bold BI using Helm](../helm/README.md).

## Before you begin

Make sure that the following are ready:

1. **[kubectl](https://kubernetes.io/docs/tasks/tools/#kubectl)** is installed on your computer.
2. **A Kubernetes cluster** (version 1.29 or later) is created and you are connected to it. See [Create and connect to a cluster](pre-requisites.md#create-and-connect-to-a-cluster).
3. **Storage** for the Bold BI application data is ready. See the [Storage Configuration Guide](storage.md).

   | Cluster | Recommended storage |
   | --- | --- |
   | Amazon EKS | Amazon S3 (object storage) |
   | Azure AKS | Azure Blob Storage (object storage) |
   | Oracle OKE | OCI Object Storage (object storage) |
   | Google GKE | GCP Filestore (file storage) |

4. **A database server** (PostgreSQL, Microsoft SQL Server, MySQL, or Oracle) is reachable from the cluster. You can enter the connection details during deployment or in the browser during application startup.
5. **(Optional)** A DNS name and an SSL certificate for the Bold BI site.

For the full list of requirements, see [Prerequisites](../README.md#prerequisites).

## Choose your cluster

Follow the guide for your Kubernetes provider:

| Provider | Guide |
| --- | --- |
| Amazon Elastic Kubernetes Service (EKS) | [Deploy Bold BI on Amazon EKS](amazon-eks.md) |
| Microsoft Azure Kubernetes Service (AKS) | [Deploy Bold BI on Azure AKS](microsoft-aks.md) |
| Oracle Kubernetes Engine (OKE) | [Deploy Bold BI on Oracle OKE](oracle-oke.md) |
| Google Kubernetes Engine (GKE) | [Deploy Bold BI on Google GKE](google-gke.md) |
| Alibaba Cloud Kubernetes (ACK) | [Deploy Bold BI on Alibaba ACK](FAQ/how-to-deploy-bold-bi-in-an-ack-cluster.md) |

All deployment manifests are in the [deploy](../deploy/) folder of this repository.

## Upgrade Bold BI

To upgrade an existing deployment to the latest version, see [Upgrade Bold BI](upgrade.md).
