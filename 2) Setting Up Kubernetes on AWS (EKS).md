# Setting Up Kubernetes on AWS (EKS)

This lesson creates an Amazon EKS cluster, configures `kubectl`, and runs a Pod with a Service. The examples use Linux x86-64 and AWS Region `ap-south-1`; change the region and tool downloads to match your environment.

> **Cost reminder:** EKS control planes, EC2 worker nodes, storage, and load balancers can incur charges. Review current AWS pricing and delete practice resources when finished.

## 1. Prerequisites

- An AWS account and an IAM identity for day-to-day work. Avoid using the root account.
- Permissions to create EKS clusters, EC2/VPC resources, and the required IAM roles and policies. Cluster creation may require `iam:PassRole`.
- An AWS CLI profile with valid credentials and a default or explicitly selected Region.
- `eksctl` to create the cluster. Install `kubectl` after cluster creation so you can match its version to the cluster.

### Install and configure the AWS CLI

Install AWS CLI v2 using the [official installation guide](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html). For IAM Identity Center (SSO), configure a profile and sign in:

```bash
aws configure sso --profile eks-lab
aws sso login --profile eks-lab
export AWS_PROFILE=eks-lab
aws sts get-caller-identity
```

`aws sts get-caller-identity` should return the AWS account and IAM identity you intend to use. If you use another credential method, configure it according to your organization's policy.

### Install eksctl

On Linux x86-64, download the latest release from the official `eksctl` project:

```bash
curl --silent --location \
  "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" \
  | tar xz -C /tmp
sudo install -o root -g root -m 0755 /tmp/eksctl /usr/local/bin/eksctl
eksctl version
```

For macOS, Windows, Linux ARM, or package-manager installation, follow the [`eksctl` installation guide](https://eksctl.io/installation/).

## 2. Create an EKS cluster

`eksctl` creates the EKS control plane and a managed node group, along with the required supporting resources. This example creates two `t3.medium` worker nodes; select a supported instance type and size appropriate for your region and workload.

```bash
export AWS_REGION=ap-south-1
export CLUSTER_NAME=cdec-eks

eksctl create cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --managed \
  --nodes 2 \
  --node-type t3.medium
```

EKS Kubernetes versions change over time. This command lets `eksctl` select a supported version for the Region. To pin a version, choose one currently offered in your Region from the [EKS Kubernetes versions page](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html) and add `--version VERSION`.

Cluster creation can take several minutes. Confirm it is ready:

```bash
eksctl get cluster --name "$CLUSTER_NAME" --region "$AWS_REGION"
```

## 3. Install kubectl and configure EKS access

The `kubectl` minor version should be within one minor version of the EKS cluster version. On Linux x86-64, install the matching client after the cluster is created:

```bash
K8S_VERSION=$(aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.version' \
  --output text)

curl -LO "https://dl.k8s.io/release/v${K8S_VERSION}.0/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
kubectl version --client
```

For macOS, Windows, Linux ARM, and checksum verification, use the [official kubectl installation guide](https://kubernetes.io/docs/tasks/tools/).

Add the cluster's connection details and an AWS token-based authentication entry to your kubeconfig:

```bash
aws eks update-kubeconfig \
  --region "$AWS_REGION" \
  --name "$CLUSTER_NAME" \
  --alias "$CLUSTER_NAME"
```

Verify the selected context and access:

```bash
kubectl config current-context
kubectl cluster-info
kubectl get nodes
```

`update-kubeconfig` configures how `kubectl` connects and obtains an AWS authentication token; it does **not** grant the IAM identity permission to use the Kubernetes API. The cluster creator is typically granted administrative access by `eksctl`. Additional IAM identities need to be granted access through EKS access entries and an associated access policy or Kubernetes group/RBAC configuration. See [Grant IAM users and roles access to Kubernetes](https://docs.aws.amazon.com/eks/latest/userguide/access-entries.html).

## 4. Pods and Services

### Pod

A **Pod** is the smallest unit Kubernetes schedules. It contains one or more containers that share the Pod's network identity and can share mounted volumes. Containers in the same Pod can communicate over `localhost`. Pods are replaceable; a new Pod can have a different name and IP.

For long-running applications, Pods are normally managed by a controller such as a **Deployment**, rather than created directly. Here we create one Pod directly to learn the basic commands.

### Service

A **Service** provides a stable network endpoint for a selected set of Pods. It continues to work as Pods are replaced, as long as the labels match its selector.

- **ClusterIP** (default): reachable from inside the cluster.
- **NodePort**: exposes a port on cluster nodes; network access and firewall rules still matter.
- **LoadBalancer**: requests an external load balancer through the cluster's configured load-balancer integration.

## 5. Main and sidecar containers

The **main container** runs the primary application. A **sidecar container** runs alongside it in the same Pod to provide supporting behavior, such as log collection or a proxy. Containers in a Pod share the network namespace and can share volumes, but each container has its own filesystem unless a volume is mounted into both.

This example has NGINX write access logs into a shared `emptyDir` volume and a BusyBox sidecar tail the log file:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-sidecar
  labels:
    app: web-sidecar
spec:
  containers:
    - name: web
      image: nginx:stable
      ports:
        - containerPort: 80
      volumeMounts:
        - name: nginx-logs
          mountPath: /var/log/nginx
    - name: log-sidecar
      image: busybox:1.37.0
      command: ["sh", "-c", "touch /var/log/nginx/access.log && tail -f /var/log/nginx/access.log"]
      volumeMounts:
        - name: nginx-logs
          mountPath: /var/log/nginx
  volumes:
    - name: nginx-logs
      emptyDir: {}
```

Save it as `web-with-sidecar.yaml` and create the Pod:

```bash
kubectl apply -f web-with-sidecar.yaml
kubectl get pod web-with-sidecar
kubectl logs web-with-sidecar -c log-sidecar
```

The sidecar log is empty until the NGINX container receives a request. `emptyDir` data lasts only for the lifetime of this Pod; it is not persistent storage.

## 6. Run your first Pod with kubectl run

Create a simple NGINX Pod:

```bash
kubectl run web --image=nginx:stable --port=80
```

`--port=80` records the container port in the Pod specification; it does not publish the Pod to the internet. Check its state and details:

```bash
kubectl get pods
kubectl get pod web -o wide
kubectl describe pod web
kubectl logs web
```

Wait until the Pod shows `Running` before proceeding. If it does not start, use `kubectl describe pod web` and `kubectl logs web` to investigate events and container output.

## 7. Expose the Pod using kubectl expose

Create an internal `ClusterIP` Service that selects the Pod by its labels:

```bash
kubectl expose pod web \
  --name=web-svc \
  --type=ClusterIP \
  --port=80 \
  --target-port=80
```

Inspect the Service and its selected backends:

```bash
kubectl get service web-svc
kubectl describe service web-svc
kubectl get endpointslice \
  -l kubernetes.io/service-name=web-svc
```

To test the internal Service from your workstation without creating a public endpoint, forward a local port:

```bash
kubectl port-forward service/web-svc 8080:80
```

Keep that command running, open a second terminal, and request the page:

```bash
curl http://127.0.0.1:8080
```

### Optional: request an external load balancer

If you have configured a compatible AWS load-balancer integration, you can request a `LoadBalancer` Service:

```bash
kubectl expose pod web \
  --name=web-lb \
  --type=LoadBalancer \
  --port=80 \
  --target-port=80

kubectl get service web-lb --watch
```

On EKS, provisioning requires a configured integration, such as EKS Auto Mode or the AWS Load Balancer Controller, plus suitable permissions and networking. A `LoadBalancer` Service may create billable AWS resources. Do not assume it is publicly reachable; check its annotations, subnets, security groups, and AWS configuration.

## 8. Clean up

Delete the standalone Pods and Services created by this lesson:

```bash
kubectl delete pod web web-with-sidecar --ignore-not-found
kubectl delete service web-svc web-lb --ignore-not-found
```

When you no longer need the practice cluster, delete it to avoid ongoing charges:

```bash
eksctl delete cluster --name "$CLUSTER_NAME" --region "$AWS_REGION"
```

Confirm that the cluster and any separately created load balancers or other resources are gone in the AWS console.

## Quick reference

| Command | Purpose |
| --- | --- |
| `eksctl create cluster` | Create an EKS cluster |
| `aws eks update-kubeconfig` | Configure kubectl connection and authentication |
| `kubectl get nodes` | List worker nodes |
| `kubectl run NAME --image=IMAGE` | Create a Pod |
| `kubectl expose pod NAME` | Create a Service for a Pod |
| `kubectl get pods,services` | List Pods and Services |
| `kubectl describe pod NAME` | Inspect Pod details and events |
| `kubectl logs POD -c CONTAINER` | Read a container's logs |
