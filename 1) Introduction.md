# Introduction to Kubernetes

## What is Kubernetes?

**Kubernetes**, often shortened to **K8s**, is an open-source platform for deploying, scaling, and operating containerized applications across a group of machines. A group of machines managed together is called a **cluster**.

Kubernetes is declarative: you describe the state you want (for example, three copies of a web application), and Kubernetes continually works to make the actual cluster state match that description. Kubernetes was originally developed at Google and is now an open-source project hosted by the Cloud Native Computing Foundation (CNCF).

Kubernetes does not build application containers. A container image is built and made available to a registry; Kubernetes schedules and manages containers created from that image.

## Why do we need orchestration?

Running a few containers on one machine can be done manually. As an application grows across machines and needs to remain available, manual operations become difficult and error-prone. A container orchestration platform coordinates those operations.

Without orchestration, teams may need to:

- Start, stop, and replace containers manually when machines or processes fail.
- Decide which machine has enough CPU and memory for each workload.
- Scale application instances as demand changes.
- Keep containers reachable through stable network addresses and service discovery.
- Coordinate application updates while minimizing disruption, and recover from bad releases.
- Manage application configuration and persistent storage consistently.
- Monitor the desired number of instances and correct drift from that desired state.

An orchestrator automates much of this work. It does not remove the need for application monitoring, backups, capacity planning, or sound operational practices.

## Why Kubernetes?

Kubernetes is a widely adopted orchestration platform with a consistent API and a large ecosystem. Its core capabilities include:

- **Declarative management:** Store the desired configuration as API objects, commonly written in YAML.
- **Scheduling:** Place Pods on suitable nodes according to available resources and scheduling rules.
- **Self-healing:** Restart containers according to their restart policy and replace Pods managed by a controller when they fail or disappear.
- **Scaling:** Change the number of application replicas manually or, with additional configuration, scale based on metrics.
- **Service discovery and networking:** Give groups of Pods a stable way to be discovered and reached.
- **Progressive releases:** Deployments can roll out new versions gradually and support rollbacks.
- **Portability and extensibility:** Kubernetes runs on local machines, cloud platforms, and on-premises infrastructure; add-ons and custom resources extend its functionality.

Kubernetes is not automatically the right choice for every application. It introduces a learning and operating cost, and it does not by itself guarantee zero downtime, secure configuration, or correct application behavior.

## Kubernetes architecture

A Kubernetes **cluster** has a **control plane** and one or more **worker nodes**. The control plane coordinates the cluster; worker nodes run application Pods.

```text
 kubectl / clients
        |
        v
+-------------------------- Control plane --------------------------+
| API server <----> etcd       Scheduler       Controller manager   |
|                                  |          Cloud controller*     |
+----------------------------------|--------------------------------+
                                   | assigns Pods
                 +-----------------+-----------------+
                 v                                   v
          +-- Worker node --+                 +-- Worker node --+
          | kubelet         |                 | kubelet         |
          | runtime         |                 | runtime         |
          | Pods            |                 | Pods            |
          | networking*     |                 | networking*     |
          +-----------------+                 +-----------------+

* Cloud controller and networking implementations depend on the cluster.
```

### Control plane components

- **kube-apiserver:** The front door to the Kubernetes API. Users, command-line tools, and cluster components interact with the cluster through it. It validates requests and exposes cluster objects.
- **etcd:** The consistent key-value store that holds Kubernetes cluster data, including desired and observed object state. Protecting and backing up etcd is important for self-managed clusters.
- **kube-scheduler:** Selects a suitable node for each newly created, unscheduled Pod, considering resource requests, constraints, and node availability. It chooses a node; it does not start the container.
- **kube-controller-manager:** Runs controllers that observe the API and reconcile actual state toward desired state. For example, a Deployment's controllers maintain the requested number of Pods.
- **cloud-controller-manager (when used):** Integrates Kubernetes with a cloud provider for features such as cloud nodes, routes, or load balancers.

### Worker node components

- **kubelet:** The node agent. It watches for Pods assigned to its node and works with the container runtime to make them run; it also reports node and Pod status.
- **Container runtime:** Pulls images and runs containers through the Container Runtime Interface (CRI). Common runtimes include containerd and CRI-O. Docker Engine is not itself a Kubernetes CRI runtime in current Kubernetes releases.
- **Node networking:** A network implementation provides Pod connectivity. `kube-proxy` is commonly used to implement Service networking, though some network implementations provide equivalent functionality without it.

Storage and network integrations are commonly supplied by **CSI** (Container Storage Interface) and **CNI** (Container Network Interface) plugins. Exact components vary by Kubernetes distribution and cloud provider.

### Important Kubernetes objects

- **Pod:** The smallest unit Kubernetes schedules. A Pod contains one or more closely related containers that share network identity and may share volumes.
- **Deployment:** Manages stateless application replicas and rolling updates, usually through ReplicaSets.
- **Service:** Provides a stable network endpoint for a changing set of Pods.
- **ConfigMap / Secret:** Provide configuration data to workloads. Secrets still require suitable access controls and encryption practices.
- **PersistentVolumeClaim (PVC):** Requests persistent storage for a workload.

## Pod lifecycle

A Pod is an ephemeral workload object, not a durable machine. If a Pod is deleted or replaced, its replacement is a new Pod with a new identity and it may have a different IP address. Controllers such as Deployments create replacement Pods when needed; Kubernetes does not automatically recreate every standalone Pod.

### From desired state to a running Pod

1. A user or deployment system submits a Pod or controller specification to the **API server**.
2. The API server validates the request and stores the object in **etcd**.
3. Controllers notice the desired state and create any required Pod objects.
4. The **scheduler** chooses a worker node for each unscheduled Pod.
5. That node's **kubelet** asks the container runtime to prepare the Pod sandbox, pull images as needed, and start its containers.
6. The kubelet reports status and probe results. Controllers continue reconciling the observed state with the desired state.

### Pod phases

The Pod `status.phase` is a high-level summary, not a complete description of application health:

| Phase | Meaning |
| --- | --- |
| `Pending` | The Pod has been accepted, but one or more containers are not ready to run yet. It may be waiting for scheduling, image download, or setup. |
| `Running` | The Pod is bound to a node and its containers have been created. This does **not** necessarily mean the application is ready to serve traffic. |
| `Succeeded` | All containers in the Pod have terminated successfully and will not be restarted. Common for completed Jobs. |
| `Failed` | All containers have terminated, and at least one terminated unsuccessfully. |
| `Unknown` | The control plane could not determine the Pod's state, often because it cannot communicate with the node. |

These are API phases, not a guaranteed step-by-step sequence. For example, a Pod can move from `Pending` to `Running`, then to `Succeeded` or `Failed`.

### Container restarts, probes, and termination

- A container that exits may be restarted on the same Pod according to its Pod's `restartPolicy` (`Always`, `OnFailure`, or `Never`). A restart is not the same as creating a new Pod.
- A **startup probe** gives a slow-starting application time to initialize. A **liveness probe** detects a container that should be restarted. A **readiness probe** determines whether it should receive traffic. Configure probes for the application's behavior.
- When a Pod is deleted, Kubernetes normally marks it for termination, allows a grace period for shutdown, and sends a termination signal to its containers. If they do not stop before the grace period expires, they can be forcefully terminated.
- A controller may then create a replacement Pod to restore the desired replica count. The new Pod is separate from the terminated Pod.

## Ways to create a Kubernetes cluster

The best method depends on whether the goal is local learning, development, production, or managing the infrastructure yourself. Cluster creation and ongoing cluster operations are separate responsibilities: a managed control plane does not automatically operate or secure every application running in the cluster.

| Method | Where it runs | Typical use and notes |
| --- | --- | --- |
| **minikube** | Local computer; supports several drivers | Beginner learning and local development. Can run a single-node or multi-node local cluster. |
| **kind** (Kubernetes IN Docker) | Local computer, using containers as nodes | Fast, reproducible local clusters, especially for testing Kubernetes configurations. |
| **Docker Desktop Kubernetes** | Local computer | Convenient local development when enabled in Docker Desktop. |
| **kubeadm** | Your own VMs or servers | Bootstraps a self-managed cluster. You operate the hosts, control plane availability, upgrades, networking, storage, and backups. |
| **k3s** | Local, edge, or small server environments | Lightweight Kubernetes distribution suited to resource-constrained or simpler deployments. |
| **EKS (Amazon Elastic Kubernetes Service)** | AWS | Managed Kubernetes control plane. You still configure and operate worker capacity, networking, access, and workloads according to your setup. |
| **GKE (Google Kubernetes Engine)** | Google Cloud | Managed Kubernetes service with Google Cloud integrations and different operating modes. |
| **AKS (Azure Kubernetes Service)** | Microsoft Azure | Managed Kubernetes service integrated with Azure. |
| **Other hosted or self-managed distributions** | Cloud, data center, or hybrid environments | Examples include OpenShift and other Kubernetes distributions; features and operational responsibilities differ. |

### Quick selection guide

- **Learn Kubernetes locally:** Start with minikube or kind.
- **Test manifests and automation in CI:** kind is commonly used for short-lived test clusters.
- **Learn cluster administration on VMs:** Use kubeadm, understanding that you own cluster operations.
- **Run production workloads in a cloud:** Compare EKS, GKE, and AKS based on existing cloud services, team skills, compliance, cost, and operational needs.

## Summary

Kubernetes orchestrates containerized workloads by accepting declarative desired state, scheduling Pods onto nodes, and running controllers that continuously reconcile cluster state. Understanding the control plane, worker components, Pod lifecycle, and the difference between local, self-managed, and managed cluster options provides a foundation for the later Kubernetes topics.