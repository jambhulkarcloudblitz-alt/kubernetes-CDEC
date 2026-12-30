# Kubernetes Networking Fundamentals

Kubernetes networking connects containers, Pods, Services, nodes, and clients outside the cluster. The examples below use HTTP on port 80. The actual IP ranges and networking behavior depend on the cluster network plugin and cloud configuration.

## Kubernetes network model

Kubernetes assigns each Pod an IP address. A Container Network Interface (**CNI**) plugin implements Pod networking so that Pods can communicate across nodes. Network policies or cloud firewalls may restrict that traffic.

```text
Client outside cluster
       |
       v
LoadBalancer address or NodeIP:NodePort
       |
       v
Service (stable address / DNS name)
       |
       v
PodIP:container listening port
```

In the standard Kubernetes network model, a Pod can reach another Pod by its IP without application-level address translation. A Pod IP is not usually a stable application endpoint, however, so workloads commonly connect through a **Service**.

## Intra-Pod communication

**Intra-Pod** communication is communication between containers in the same Pod. Those containers share the Pod's network namespace:

- They use the same Pod IP and can communicate through `localhost`.
- They share the same port space. Two containers cannot both listen on the same address and port in that Pod.
- They can share files only when a shared volume is mounted into both containers; their container filesystems are otherwise separate.

For example, a sidecar can make an HTTP request to a web container in the same Pod at `http://127.0.0.1:80`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: intra-pod-demo
spec:
  containers:
    - name: web
      image: nginx:stable
      ports:
        - containerPort: 80
    - name: client
      image: busybox:1.37.0
      command:
        - sh
        - -c
        - while true; do wget -qO- http://127.0.0.1:80/; sleep 10; done
```

Save as `intra-pod-demo.yaml` and run:

```bash
kubectl apply -f intra-pod-demo.yaml
kubectl get pod intra-pod-demo
kubectl logs intra-pod-demo -c client
```

The client container repeatedly requests NGINX over the shared loopback interface. The `containerPort` declaration documents the port; the NGINX process is what actually listens on it.

## Inter-Pod communication

**Inter-Pod** communication is communication between different Pods. Each Pod has its own IP, and the CNI plugin provides the network path between Pods, including Pods on different nodes.

Pods can contact each other directly by Pod IP, but that address can change when a Pod is replaced. A **Service** gives clients a stable name and virtual IP, and directs requests to matching, ready Pods.

This example creates two NGINX replicas and an internal Service:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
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
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

Save as `web-network.yaml`, then apply and inspect:

```bash
kubectl apply -f web-network.yaml
kubectl get pods -l app=web -o wide
kubectl get service web
kubectl get endpointslice -l kubernetes.io/service-name=web
```

From another Pod, request the Service by its DNS name:

```bash
kubectl run net-client \
  --rm -it \
  --restart=Never \
  --image=busybox:1.37.0 \
  -- wget -qO- http://web
```

The name `web` resolves to the Service in the same namespace. From a different namespace, use `web.<namespace>` or the fully qualified name `web.<namespace>.svc.cluster.local`. Requests to the Service are routed to one of the selected ready Pod endpoints.

## Understand the addresses and ports

| Term | What it identifies | Example |
| --- | --- | --- |
| **Pod IP** | Network address assigned to one Pod. It can change when that Pod is replaced. | `10.244.1.12` |
| **Container port** | Port on which an application inside the Pod listens. `containerPort` in a manifest is descriptive; it does not publish or open the port. | `80` |
| **Node IP** | Address of a worker machine (VM or EC2 instance). Nodes may have private and, depending on configuration, public addresses. | `192.168.1.20` |
| **Service port** | Port clients use on the Service. The Service forwards traffic to its endpoints' `targetPort`. | `80` |
| **NodePort** | Service port opened on each node, forwarding to the Service's endpoints. The default allocated range is `30000–32767`. | `32080` |
| **LoadBalancer address** | Address or DNS name supplied by an external load-balancer integration for a `LoadBalancer` Service. | `a1b2c3.example.net` |

These are different layers, not interchangeable port numbers. For example:

```text
NodeIP:32080  ->  Service  ->  PodIP:80
```

The client connects to NodePort `32080`; the application still listens on port `80` inside the Pod.

## Expose a Service with NodePort

Create a NodePort Service for the Deployment:

```bash
kubectl expose deployment web \
  --name=web-nodeport \
  --type=NodePort \
  --port=80 \
  --target-port=80
```

Find the assigned NodePort and node addresses:

```bash
kubectl get service web-nodeport
kubectl get nodes -o wide
```

If the output shows NodePort `32080`, a client that can route to a node and is allowed by its firewall/security-group rules can request:

```text
http://<NODE_IP>:32080
```

NodePort is not automatically internet-accessible. The node must be reachable, and network controls must allow the traffic. Avoid exposing a node port broadly unless that is intentional.

## Expose a Service with a cloud LoadBalancer

A Service of type `LoadBalancer` asks the cluster's cloud integration to provision a load balancer:

```bash
kubectl expose deployment web \
  --name=web-lb \
  --type=LoadBalancer \
  --port=80 \
  --target-port=80

kubectl get service web-lb --watch
```

When provisioning completes, `kubectl get service web-lb` may show an external IP or hostname in `EXTERNAL-IP`. The load balancer forwards traffic to Service endpoints; those endpoints are the ready Pods selected by the Service.

On EKS, provisioning requires a configured integration, such as EKS Auto Mode or the AWS Load Balancer Controller, along with suitable IAM permissions and networking. An external address is not necessarily public: load-balancer scheme, subnet selection, security rules, and annotations determine reachability. Cloud load balancers can incur charges.

## Traffic flow examples

### Two containers in one Pod

```text
client container -> localhost:80 -> web container
```

Both containers share a network namespace and Pod IP, so they use loopback and the web container's listening port.

### Pod to Pod through a Service

```text
client Pod -> web Service DNS name -> Service endpoint -> web Pod IP:80
```

The client uses a stable Service name rather than depending on a replaceable Pod IP.

### External client through NodePort

```text
client -> Node IP:NodePort -> Service -> web Pod IP:targetPort
```

### External client through LoadBalancer

```text
client -> load-balancer address:Service port -> Service -> web Pod IP:targetPort
```

## Useful inspection commands

```bash
kubectl get pods -o wide
kubectl get nodes -o wide
kubectl get services
kubectl describe service web
kubectl get endpointslice -l kubernetes.io/service-name=web
```

## Cleanup

Remove the resources created in these examples:

```bash
kubectl delete pod intra-pod-demo --ignore-not-found
kubectl delete deployment web --ignore-not-found
kubectl delete service web-nodeport web-lb --ignore-not-found
kubectl delete service web --ignore-not-found
```

## Summary

- Containers in one Pod share its network namespace and can communicate over `localhost`.
- Pods have distinct IP addresses; CNI provides Pod networking, while policy and infrastructure can restrict traffic.
- Pod IPs can change. Services provide stable DNS names and route traffic to matching, ready Pods.
- `containerPort` describes the application port; it does not publish it.
- NodePort uses `NodeIP:NodePort`; external reachability depends on routing and firewall rules.
- LoadBalancer uses a configured cloud integration and may create billable infrastructure.