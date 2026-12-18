# Migrate Bold BI from a Persistent Volume to OCI Object Storage

This guide explains how to move the Bold BI application data (`app_data`) from a Persistent Volume (PV) to **OCI Object Storage** in a Helm-based deployment on Oracle OKE. After the migration, Bold BI no longer needs a file share.

## Overview

The migration has three stages:

1. **Connect Bold BI to OCI Object Storage** while the Persistent Volume is still attached.
2. **Copy the data** from the Persistent Volume to OCI Object Storage with the Bold BI migration utility.
3. **Remove the Persistent Volume** settings and upgrade again.

## Before you begin

* **Back up your data.** Take a snapshot or backup of the file share and of the Bold BI database.
* **Plan a maintenance window.** Some Bold BI services are unavailable during the migration.
* **Create the OCI Object Storage bucket or container and credentials** as described in the [Storage Configuration Guide](../storage.md#oci-object-storage-oke).
* **Have your Helm release name and the values file** that you used for installation (for example `boldbi` and `my-values.yaml`).

## Step 1: Update the Bold BI Helm repository

```sh
helm repo update
```

If you see `404 Not Found` for `https://boldbi.github.io/boldbi-kubernetes`, the repository was added with an old URL. Add it again:

```sh
helm repo remove boldbi
helm repo add boldbi https://boldbi.github.io/boldbi-server-in-kubernetes
helm repo update
```

## Step 2: Update the image version

In `my-values.yaml`, set the image repository and tag to the latest version:

```yaml
image:
  repo: syncfusion
  tag: 17.3.14
```

## Step 3: Send logs to the console

Set the logging output to `console` so that logs stay available through `kubectl logs` after the Persistent Volume is removed:

```yaml
logging:
  level: "both"        # info | error | both
  output: "console"    # console | file | both
```

## Step 4: Add the OCI Object Storage settings

Add the OCI Object Storage settings to `my-values.yaml`. **Keep your existing `persistentVolume` settings for now.** The migration utility reads the data from the Persistent Volume in Step 7.

```yaml
ociStorage:
  enabled: true                       # Must be true
  accessKey: "<access-key>"
  secretKey: "<secret-key>"
  bucketName: "boldbi-appdata"
  namespace: "<object-storage-namespace>"
  region: "us-ashburn-1"
  rootFolderName: "boldbi"
  storageType: 4                      # Do not change
```

![OCI storage values](images/oci_storage.png)

For a description of each value, see the [Storage Configuration Guide](../storage.md#oci-object-storage-oke).

## Step 5: Upgrade the deployment

```sh
helm upgrade boldbi boldbi/boldbi -f my-values.yaml -n bold-services
```

> **Note:** After this upgrade, the `bi-web` and `bi-api` services might be temporarily unavailable. This is expected. Continue to the next step.

## Step 6: Open a shell in the id-web pod

1. Check that the pods are running:

   ```sh
   kubectl get pods -n bold-services
   ```

   ![Pod status](images/pod_status_oci.png)

2. Open a shell in the `id-web` pod:

   ```sh
   kubectl exec -it deployment/id-web-deployment -n bold-services -- bash
   ```

   ![Pod exec](images/pod_exec.png)

## Step 7: Run the migration utility

Inside the pod, run:

```sh
cd /application/utilities/adminutils
dotnet Syncfusion.Server.Commands.Utility.dll migrate storage pv-to-oci
```

![Migration utility](images/run_utility.png)

Wait until the utility reports that the migration completed successfully, and then type `exit` to leave the pod.

## Step 8: Remove the Persistent Volume settings and upgrade again

1. In `my-values.yaml`, remove or clear all `persistentVolume` settings for your provider.

   ![Remove PV settings](images/remove_pv.png)

2. Upgrade again:

   ```sh
   helm upgrade boldbi boldbi/boldbi -f my-values.yaml -n bold-services
   ```

## Step 9: Verify the migration

1. Wait until all pods are `Running`:

   ```sh
   kubectl get pods -n bold-services
   ```

   ![Pod status without PV](images/pod_status_without_pv.png)

2. Open Bold BI with your application URL, sign in, and check that your dashboards, data sources, and settings are present.
3. In the cloud console, check that the Bold BI files are in the root folder of your OCI Object Storage bucket or container.

The migration is complete, and Bold BI now runs on **OCI Object Storage**. Keep the old file share and its backup until you have confirmed that everything works, and then delete them to stop paying for them.
