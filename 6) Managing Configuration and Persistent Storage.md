# Managing Configuration and Persistent Storage

This lesson covers ConfigMaps and Secrets for application configuration, then PersistentVolumes (PVs) and PersistentVolumeClaims (PVCs) for durable storage. The EBS example is for Amazon EKS and requires the AWS EBS Container Storage Interface (CSI) driver.

## ConfigMaps

A **ConfigMap** stores non-confidential configuration separately from a container image. Pods can consume its values as environment variables or mounted files. Do not put passwords, tokens, private keys, or other sensitive values in a ConfigMap.

Example `app-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_MODE: "production"
  LOG_LEVEL: "info"
```

Create a Pod that reads these values as environment variables and files:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
    - name: app
      image: busybox:1.37.0
      command:
        - sh
        - -c
        - echo "mode=$APP_MODE log-level=$(cat /etc/app-config/LOG_LEVEL)"; sleep 3600
      env:
        - name: APP_MODE
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: APP_MODE
      volumeMounts:
        - name: config-files
          mountPath: /etc/app-config
          readOnly: true
  volumes:
    - name: config-files
      configMap:
        name: app-config
```

Save these as `app-config.yaml` and `config-demo.yaml`, then apply and inspect:

```bash
kubectl apply -f app-config.yaml
kubectl apply -f config-demo.yaml
kubectl wait --for=condition=Ready pod/config-demo --timeout=120s
kubectl logs config-demo
kubectl exec config-demo -- cat /etc/app-config/APP_MODE
```

ConfigMap values exposed as environment variables do not update in an already running process; restart or roll out the Pod to consume changed values. Mounted ConfigMap files are updated eventually, except when mounted using `subPath`. Applications may still need to reload changed files. ConfigMaps are not intended for large data files.

## Secrets

A **Secret** stores sensitive configuration such as credentials or tokens and can be consumed as environment variables or mounted files. Kubernetes Secret values are base64-encoded in the API representation; **base64 is not encryption**. Limit access with RBAC, enable encryption at rest for the cluster's Secret data, and avoid committing real Secret values to source control.

For example, create a Secret from local files instead of putting credentials in a manifest:

```bash
kubectl create secret generic app-credentials \
  --from-file=username=./username.txt \
  --from-file=password=./password.txt
```

Keep those input files out of source control and protect them with appropriate local permissions. This creates a namespaced Secret; run it in the namespace where the consuming Pod will run.

Reference one Secret key as an environment variable:

```yaml
env:
  - name: APP_USERNAME
    valueFrom:
      secretKeyRef:
        name: app-credentials
        key: username
```

Or mount the Secret as files:

```yaml
volumeMounts:
  - name: credentials
    mountPath: /var/run/app-credentials
    readOnly: true
volumes:
  - name: credentials
    secret:
      secretName: app-credentials
```

The keys become files under `/var/run/app-credentials`. Environment variables are fixed for the lifetime of a container; mounted Secret files are updated eventually, except when mounted using `subPath`. Use a managed secrets solution, such as AWS Secrets Manager integrated with EKS, when it better fits production requirements.

## Persistent storage concepts

Container filesystems and Pod-local ephemeral storage are not a durable place for application data. Kubernetes separates a workload's storage request from its storage implementation:

```text
Pod volumeMount
      |
      v
PersistentVolumeClaim (PVC) -- request for storage, namespaced
      |
      v
PersistentVolume (PV) -- provisioned storage resource, cluster-scoped
      |
      v
Storage system (for example, an Amazon EBS volume)
```

- A **PersistentVolume (PV)** represents storage available to the cluster. It may be created by an administrator or provisioned dynamically.
- A **PersistentVolumeClaim (PVC)** requests storage by size, access mode, and optionally StorageClass. A Pod references the claim; it does not normally reference the PV directly.
- A **StorageClass** describes how Kubernetes should provision a type of storage.
- With **static provisioning**, a PV is created first and a matching PVC binds to it.
- With **dynamic provisioning**, a PVC references a StorageClass and the CSI driver creates a PV and backing volume to satisfy the claim.

Deleting a Pod does not normally delete its PVC. Data persistence, volume retention, and backups are separate concerns; a PVC is not a backup.

## Dynamic EBS volumes on EKS

Amazon EBS provides block storage volumes in a single Availability Zone. An EBS volume can be attached only to a compatible node in that same zone, so a Pod using it may not be able to move to a node in a different zone. `ReadWriteOnce` generally means the volume can be mounted read-write by one node at a time; it does not mean only one Pod on that node can use it.

### Prerequisites: EBS CSI driver and IAM

An EKS cluster needs the AWS EBS CSI driver to dynamically provision EBS-backed PVs. Install the **Amazon EBS CSI managed add-on** and configure its controller with the required AWS IAM permissions, using EKS Pod Identity or IAM Roles for Service Accounts (IRSA). The role used by the driver must have the AWS-managed `AmazonEBSCSIDriverPolicy` attached.

For a role already configured for IRSA, the add-on can be installed with:

```bash
aws eks create-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name aws-ebs-csi-driver \
  --service-account-role-arn "$EBS_CSI_ROLE_ARN" \
  --region "$AWS_REGION"
```

If the add-on is already installed, inspect it rather than creating it again:

```bash
aws eks describe-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name aws-ebs-csi-driver \
  --region "$AWS_REGION"

kubectl get csidriver ebs.csi.aws.com
kubectl get pods -n kube-system
```

The role ARN, trust relationship, and identity setup must match your chosen method. Follow the [AWS EBS CSI driver guide](https://docs.aws.amazon.com/eks/latest/userguide/ebs-csi.html) for the current Pod Identity or IRSA steps. Installing the add-on without its required IAM permissions is not sufficient.

### StorageClass, PVC, and Pod manifest

Save the following as `ebs-demo.yaml`. The StorageClass names the EBS CSI provisioner and requests `gp3` volumes. `WaitForFirstConsumer` delays provisioning until a Pod uses the claim, so Kubernetes can select a compatible Availability Zone.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: ebs-gp3
provisioner: ebs.csi.aws.com
parameters:
  type: gp3
  fsType: ext4
volumeBindingMode: WaitForFirstConsumer
allowVolumeExpansion: true
reclaimPolicy: Retain
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: ebs-gp3
  resources:
    requests:
      storage: 4Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: ebs-demo
spec:
  containers:
    - name: app
      image: busybox:1.37.0
      command:
        - sh
        - -c
        - while true; do date >> /data/visits.txt; sleep 10; done
      volumeMounts:
        - name: app-storage
          mountPath: /data
  volumes:
    - name: app-storage
      persistentVolumeClaim:
        claimName: app-data
```

The StorageClass uses `Retain` so deleting the claim does not automatically delete the backing EBS volume. Retained volumes may continue to incur charges and require manual cleanup.

Apply and inspect the resources:

```bash
kubectl apply -f ebs-demo.yaml
kubectl wait --for=condition=Ready pod/ebs-demo --timeout=5m
kubectl get pod,pvc,pv
kubectl describe pvc app-data
kubectl exec ebs-demo -- cat /data/visits.txt
```

Because the StorageClass uses `WaitForFirstConsumer`, the PVC may remain `Pending` until the Pod is scheduled. After the volume is provisioned, the claim should become `Bound`. Inspect events with `kubectl describe pvc app-data` if provisioning does not complete.

To confirm the data survives Pod replacement, delete and recreate the Pod while keeping the PVC:

```bash
kubectl delete pod ebs-demo
kubectl apply -f ebs-demo.yaml
kubectl wait --for=condition=Ready pod/ebs-demo --timeout=5m
kubectl exec ebs-demo -- cat /data/visits.txt
```

EBS is not shared multi-AZ file storage. Do not expect a `ReadWriteOnce` EBS volume to be mounted read-write by nodes in multiple Availability Zones. For shared file storage, evaluate Amazon EFS and the appropriate CSI driver.

### EBS cleanup and retention

Delete the demo Pod and PVC only when its data is no longer needed:

```bash
kubectl delete pod ebs-demo
kubectl delete pvc app-data
kubectl get pv
```

With the example's `Retain` reclaim policy, deleting the PVC leaves the PV and EBS volume for manual recovery or deletion. Verify the PV and backing volume before removing them; deleting a PV or EBS volume can permanently destroy data. Remove the sample StorageClass when no other PVCs use it:

```bash
kubectl delete storageclass ebs-gp3
```

## Quick comparison

| Resource | Purpose |
| --- | --- |
| ConfigMap | Non-sensitive application configuration |
| Secret | Sensitive configuration, subject to access control and encryption safeguards |
| PVC | A workload's request for persistent storage |
| PV | The cluster's representation of provisioned storage |
| StorageClass | Rules and provisioner used for dynamic volume creation |