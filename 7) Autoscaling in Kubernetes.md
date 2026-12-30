
# Autoscaling in Kubernetes

Autoscaling adjusts application replicas or cluster capacity in response to workload and resource needs. Kubernetes has several autoscaling approaches; they act on different parts of the system and can be used together.

## Types of autoscaling

### Horizontal Pod Autoscaler (HPA)

The **Horizontal Pod Autoscaler** changes the number of Pod replicas for a scalable workload such as a Deployment or StatefulSet. It can use CPU, memory, custom, or external metrics. For example, an HPA can add replicas when average CPU utilization exceeds its target and scale back down when demand decreases.

HPA is part of Kubernetes, but collecting resource metrics requires a metrics API provider, commonly **Metrics Server** for CPU and memory. Custom and external metrics require their corresponding metrics adapters.

### Vertical Pod Autoscaler (VPA)

The **Vertical Pod Autoscaler** recommends or adjusts a Pod's CPU and memory requests (and optionally limits, depending on configuration). It is an additional component, not a built-in Kubernetes controller. Applying changed recommendations may require restarting Pods.

HPA and VPA can complement each other, but avoid having both independently manage CPU or memory in ways that conflict. In particular, changing CPU requests changes the utilization percentage that a CPU-based HPA observes.

### Node autoscaling

**Node autoscaling** changes the number or size of worker nodes. Cluster Autoscaler and Karpenter are common provisioning options; cloud distributions may also provide a managed node autoscaler.

Node autoscaling can add capacity when Pods cannot be scheduled because of insufficient resources and may remove underused nodes when their Pods can move elsewhere. It needs a compatible node group or provisioning configuration and does not replace Pod-level autoscaling.

### Event-driven autoscaling

Tools such as **KEDA** extend autoscaling to event sources and metrics such as queue depth. KEDA is an add-on, not part of the Kubernetes core.

| Autoscaler | What it changes | Typical signal |
| --- | --- | --- |
| HPA | Number of Pod replicas | CPU, memory, custom, or external metrics |
| VPA | CPU/memory requests for Pods | Observed resource use and recommendations |
| Node autoscaler | Number or size of worker nodes | Unschedulable Pods or node utilization |
| KEDA (add-on) | Pod replicas, usually through HPA | Event or external system metrics |

## HPA prerequisites

Before creating an HPA:

1. The target must be a scalable workload, such as a Deployment.
2. The target containers need CPU `resources.requests` when using a CPU utilization target. Utilization is measured as a percentage of the requested CPU.
3. Metrics Server must be installed and healthy for CPU and memory resource metrics. Check with:

   ```bash
   kubectl get apiservice v1beta1.metrics.k8s.io
   kubectl top nodes
   kubectl top pods
   ```

   If the Metrics API is unavailable, install a version compatible with your cluster by following the [Metrics Server installation guide](https://github.com/kubernetes-sigs/metrics-server).

## Deployment and HPA manifests

This example runs an NGINX Deployment and scales between two and eight replicas based on average CPU utilization. Save the Deployment as `web-deployment.yaml`:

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
            - name: http
              containerPort: 80
          resources:
            requests:
              cpu: 100m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

Save the HPA as `web-hpa.yaml`:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

The target of `60` means the HPA aims for average CPU use around 60% of the requested CPU across the target Pods; it does not mean 60% of the node's CPU capacity. The HPA adjusts replicas within the configured minimum and maximum. It makes scaling decisions periodically, so changes are not instantaneous.

Apply the Deployment first, then the HPA:

```bash
kubectl apply -f web-deployment.yaml
kubectl rollout status deployment/web
kubectl apply -f web-hpa.yaml
```

Inspect scaling and metrics:

```bash
kubectl get deployment web
kubectl get hpa web-hpa
kubectl describe hpa web-hpa
kubectl top pods
```

The HPA reports `unknown` metrics or cannot scale if its metrics API is unavailable or the relevant resource requests are missing. Check the HPA events with `kubectl describe hpa web-hpa`.

Once HPA manages a workload, treat its replica count as autoscaler-controlled. Reapplying a Deployment manifest that sets `spec.replicas` can reset the count; use a workflow that does not continually overwrite the HPA's replica decisions.

## Notes

- HPA scales replicas, not worker nodes. If new Pods cannot be scheduled, a node autoscaler may be needed as well.
- Scaling out only helps when the application can safely run multiple replicas and its dependencies can handle additional traffic.
- CPU and memory requests affect scheduling and autoscaling calculations; choose them based on measured workload behavior.
- `kubectl scale` is a manual change and can be overwritten by the HPA's next reconciliation.

## Cleanup

Delete the HPA before or with its target Deployment:

```bash
kubectl delete -f web-hpa.yaml
kubectl delete -f web-deployment.yaml
```
