# Managing Workloads: Deployments, StatefulSets, and DaemonSets

Kubernetes workload controllers create and maintain Pods. Choose a controller based on how the application behaves: whether replicas are interchangeable, whether each Pod needs a stable identity or its own persistent storage, or whether the workload must run on each eligible node.

## Deployment

A **Deployment** manages stateless, interchangeable Pod replicas through ReplicaSets. It supports scaling and declarative rolling updates and rollbacks. If a Pod is deleted, the Deployment's controllers create a replacement to restore the desired replica count.

Use a Deployment for web servers, APIs, and other workloads where any healthy replica can handle a request.

### Deployment manifest

Save as `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - name: http
              containerPort: 80
              protocol: TCP
```

The selector must match the Pod template labels. Apply and inspect the Deployment:

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/web
kubectl get deployment,replicaset,pods -l app=web
```

In production, use an intentionally selected image version or digest instead of relying on a mutable tag such as `stable`.

## StatefulSet

A **StatefulSet** manages Pods that need stable, distinct identities. Each Pod gets a predictable ordinal name (`member-0`, `member-1`, and so on), stable network identity through a Service, and can get its own PersistentVolumeClaim (PVC) from a `volumeClaimTemplate`.

StatefulSets are useful for applications whose members need stable identity and storage, such as some databases and clustered systems. A StatefulSet does not make an application highly available by itself: the application still needs to handle replication, consistency, backups, and recovery.

StatefulSets commonly use a **headless Service** (`clusterIP: None`) for stable per-Pod DNS. For example, a Pod can have a DNS name like `member-0.member.default.svc.cluster.local` (the cluster DNS suffix may differ).

### StatefulSet manifest with per-Pod storage

Save as `statefulset.yaml`. The headless Service and StatefulSet selector use the same `app: member` label:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: member
spec:
  clusterIP: None
  selector:
    app: member
  ports:
    - name: http
      port: 80
      targetPort: 80
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: member
spec:
  serviceName: member
  replicas: 2
  selector:
    matchLabels:
      app: member
  template:
    metadata:
      labels:
        app: member
    spec:
      containers:
        - name: worker
          image: busybox:1.37.0
          command:
            - sh
            - -c
            - |
              while true; do
                date >> /data/heartbeat.txt
                sleep 30
              done &
              exec httpd -f -p 80 -h /data
          ports:
            - name: http
              containerPort: 80
          volumeMounts:
            - name: data
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi
```

This example demonstrates separate persistent storage claims, not a production database. It requires a default StorageClass or an explicitly configured storage provisioner. On EKS, confirm that a suitable StorageClass and storage driver are installed before applying it.

```bash
kubectl get storageclass
kubectl apply -f statefulset.yaml
kubectl rollout status statefulset/member
kubectl get statefulset,pods,pvc
```

By default, StatefulSet Pods are created and terminated in ordinal order, waiting for each Pod to become ready before proceeding. Each Pod gets its own claim, such as `data-member-0` and `data-member-1`. PVCs are retained by default when the StatefulSet is deleted or scaled down; inspect and remove them separately only when the data is no longer needed.

## Deployment vs StatefulSet

| Behavior | Deployment | StatefulSet |
| --- | --- | --- |
| Typical workload | Stateless, interchangeable replicas | Stateful members with distinct identity |
| Pod identity | Generated names; replicas are interchangeable | Stable ordinal names such as `member-0`, `member-1` |
| Storage | No per-replica identity by default; can use volumes | Can create a separate PVC for each Pod |
| Network identity | Usually accessed through a regular Service | Often paired with a headless Service for per-Pod DNS |
| Pod creation/update | Replicas are generally interchangeable; rolling updates supported | Ordered behavior by default; update strategy is configurable |
| Examples | Web frontends, APIs | Databases or clustered systems that require stable identity |

Use a Deployment unless the workload needs StatefulSet behavior. StatefulSet is not a substitute for application-level data replication or backups.

## DaemonSet

A **DaemonSet** ensures that a Pod runs on each node that matches its scheduling rules. When a matching node joins the cluster, the DaemonSet schedules a Pod there; when a node is removed, its Pod is removed as well.

DaemonSets are commonly used for node-level services such as log collectors, monitoring agents, and networking components. A DaemonSet does not normally use a `replicas` field: the number of Pods follows the eligible nodes. Taints, tolerations, node selectors, affinity, and other scheduling rules can limit which nodes are eligible.

### DaemonSet manifest

Save as `daemonset.yaml`:

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      containers:
        - name: agent
          image: busybox:1.37.0
          command:
            - sh
            - -c
            - |
              while true; do
                echo "Agent running on ${NODE_NAME}"
                sleep 3600
              done
          env:
            - name: NODE_NAME
              valueFrom:
                fieldRef:
                  fieldPath: spec.nodeName
```

This lightweight example prints the node name; production agents often need carefully scoped host access, volumes, or permissions according to their function.

```bash
kubectl apply -f daemonset.yaml
kubectl get daemonset node-agent
kubectl get pods -l app=node-agent -o wide
```

## Quick comparison

- **Deployment:** Maintain interchangeable replicas and roll out stateless application versions.
- **StatefulSet:** Maintain ordered Pods with stable identities and, optionally, per-Pod persistent storage.
- **DaemonSet:** Run a Pod on every node eligible under its scheduling rules.

## Cleanup

Remove the Deployment and DaemonSet examples:

```bash
kubectl delete -f deployment.yaml
kubectl delete -f daemonset.yaml
```

Remove the StatefulSet and its headless Service:

```bash
kubectl delete -f statefulset.yaml
kubectl get pvc
```

The PVCs (and their backing storage) are retained by default. Delete a specific PVC only after confirming its data is no longer needed; for this example the claim names are `data-member-0` and `data-member-1`.