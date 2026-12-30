# Working with Kubernetes YAML Manifests

## What is YAML?

**YAML** (often expanded as “YAML Ain't Markup Language”) is a human-readable data format used to describe Kubernetes objects. A YAML manifest is a declaration of the resource you want Kubernetes to create or manage; it is not a shell script.

Most manifests have four top-level fields:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example
spec:
  # Desired configuration goes here.
```

- **`apiVersion`** identifies the Kubernetes API group and version for the object.
- **`kind`** identifies the resource type, such as `Pod`, `Service`, or `ReplicaSet`.
- **`metadata`** contains identifying information such as name, namespace, and labels.
- **`spec`** describes the desired configuration. Kubernetes controllers and other components act to make the actual state match it.

Kubernetes commonly reports observed state in a **`status`** field. Usually, Kubernetes manages `status`; users declare desired state in `spec`.

### YAML basics

- Indentation defines structure. Use spaces, not tabs, and keep indentation consistent.
- `key: value` is a mapping; a dash (`-`) starts an item in a list.
- Strings that could be interpreted as another data type can be quoted, for example `version: "1.2"`.
- A line starting with `#` is a comment.
- Separate multiple Kubernetes objects in one file with `---`.
- In Kubernetes YAML, field names are case-sensitive and must match the API schema.

## Create and inspect resources

Save manifests as `.yaml` or `.yml` files, then use `kubectl`:

```bash
kubectl apply -f manifest.yaml
kubectl get -f manifest.yaml
kubectl describe -f manifest.yaml
```

`kubectl apply` creates the object if needed and updates it when the manifest changes. For a cluster-aware validation without saving changes, use:

```bash
kubectl apply --dry-run=server -f manifest.yaml
```

This requires a reachable cluster and permission to submit the request. To look up the fields for a resource, use `kubectl explain`, for example `kubectl explain pod.spec.containers`.

## Namespace

A **Namespace** is a logical scope for namespaced Kubernetes resources. It helps organize a cluster by team, project, or environment, and lets administrators apply controls such as RBAC roles, quotas, and policies within that scope.

Namespaces are **not**, by themselves, a security or network-isolation boundary. Access control and network policies must be configured separately when isolation is required.

Common built-in namespaces include:

- `default`: used when no namespace is specified.
- `kube-system`: commonly holds cluster system components.
- `kube-public`: readable by all users by default; use it only as intended.
- `kube-node-lease`: holds node lease objects used for heartbeats.

Pods and Services are namespaced; Nodes, Namespaces, PersistentVolumes, and StorageClasses are examples of cluster-scoped resources. Names of namespaced resources may be reused in different namespaces.

Create a namespace in `namespace.yaml`:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
```

Create it before applying manifests that specify `namespace: dev`:

```bash
kubectl apply -f namespace.yaml
kubectl get namespaces
```

## Pod and Service manifests

The following `app.yaml` contains two objects separated by `---`: a Pod and a Service. The `app: web` label on the Pod matches the Service selector exactly. The Service and Pod are in the same namespace.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: dev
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
---
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  namespace: dev
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: http
```

Apply and inspect the resources:

```bash
kubectl apply -f app.yaml
kubectl get pods,services -n dev
kubectl describe service web-svc -n dev
kubectl get endpointslice -n dev \
  -l kubernetes.io/service-name=web-svc
```

The Service forwards traffic received on its `port` to the selected Pod's `targetPort`. Here, the named target port `http` matches the container port named `http`. `containerPort` documents the port used by the container; it does not publish the Pod or make the application listen if it is not configured to do so.

To try the Service from your workstation without creating an external load balancer:

```bash
kubectl port-forward -n dev service/web-svc 8080:80
```

Keep the command running and, in another terminal, run `curl http://127.0.0.1:8080`.

## ReplicationController

A **ReplicationController (RC)** is a legacy Kubernetes controller that maintains a desired number of matching Pods. If a managed Pod is deleted or terminates, the controller attempts to create a replacement from its Pod template.

Example `replication-controller.yaml`:

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: web-rc
  namespace: dev
spec:
  replicas: 2
  selector:
    app: rc-web
  template:
    metadata:
      labels:
        app: rc-web
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
```

The selector must match the labels in the Pod template. Create and inspect it with:

```bash
kubectl apply -f replication-controller.yaml
kubectl get replicationcontroller,pods -n dev
```

ReplicationControllers support simple equality-based selectors. They are retained for compatibility, but are generally not chosen for new applications.

## ReplicaSet

A **ReplicaSet (RS)** also maintains a desired number of Pods selected by labels. It supports richer label selectors than a ReplicationController. A ReplicaSet is commonly managed by a **Deployment**, which adds declarative rollouts and rollbacks.

Example `replicaset.yaml`:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web-rs
  namespace: dev
spec:
  replicas: 2
  selector:
    matchLabels:
      app: rs-web
  template:
    metadata:
      labels:
        app: rs-web
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
```

The ReplicaSet selector must match the Pod template labels. Create and inspect it with:

```bash
kubectl apply -f replicaset.yaml
kubectl get replicasets,pods -n dev
```

For typical stateless applications, create a Deployment rather than a standalone ReplicaSet. The Deployment manages ReplicaSets as it updates application versions.

## ReplicationController and ReplicaSet comparison

| Feature | ReplicationController | ReplicaSet |
| --- | --- | --- |
| API version | `v1` | `apps/v1` |
| Purpose | Maintain a target number of matching Pods | Maintain a target number of matching Pods |
| Selectors | Equality-based | Equality-based and set-based |
| Current use | Legacy; kept for compatibility | Usually managed by a Deployment |
| Recommended for new apps? | No | Usually use a Deployment instead |

Neither controller performs an application rollout when its Pod template changes in the same way a Deployment does. Use Deployments for standard application rollouts.

## Useful commands

```bash
kubectl get pods -n dev
kubectl get services -n dev
kubectl get replicationcontrollers -n dev
kubectl get replicasets -n dev
kubectl get all -n dev
kubectl delete -f app.yaml
```

`kubectl get all` is a convenient overview, not a literal list of every resource in the namespace.

## Cleanup

Delete the example resources when you are finished:

```bash
kubectl delete -f app.yaml --ignore-not-found
kubectl delete -f replication-controller.yaml --ignore-not-found
kubectl delete -f replicaset.yaml --ignore-not-found
kubectl delete -f namespace.yaml
```

Deleting the `dev` Namespace also deletes the namespaced resources inside it.