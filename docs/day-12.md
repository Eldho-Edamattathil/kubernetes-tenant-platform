# Day 12 · Tenant resource quotas and container limits

## Goal

Control resource allocations in payments-dev using ResourceQuota
and LimitRange.

Configuration: platform/quotas/payments-dev.yaml

## Starting state

Three application pods were running:

- payments-api
- payments-web
- postgres-0

No ResourceQuota or LimitRange existed in the namespace.

Combined declared resources:

| Resource | Used |
|----------|------|
| CPU requests | 300m |
| Memory requests | 256Mi |
| CPU limits | 2 |
| Memory limits | 768Mi |
| Pods | 3 |

## ResourceQuota

Created ResourceQuota/payments-quota with these namespace totals:

```yaml
hard:
  requests.cpu: "1"
  requests.memory: 1Gi
  limits.cpu: "4"
  limits.memory: 2Gi
  pods: "10"
```

CPU and memory quota accounting uses declared requests and limits,
not live resource consumption. The pod quota counts non-terminal pods.

Quota does not reserve physical node capacity or guarantee scheduling.

## LimitRange

Created LimitRange/payments-container-limits:

```yaml
limits:
  - type: Container
    defaultRequest:
      cpu: 100m
      memory: 64Mi
    default:
      cpu: 500m
      memory: 128Mi
    min:
      cpu: 10m
      memory: 16Mi
    max:
      cpu: "1"
      memory: 512Mi
```

The LimitRange supplies omitted resource values and checks
per-container minimum and maximum boundaries at admission.

Applying it did not restart or resize existing application pods.

## Apply and inspect

```bash
kubectl --kubeconfig .lab/kubeconfig apply \
  -f platform/quotas/payments-dev.yaml

kubectl --kubeconfig .lab/kubeconfig describe resourcequota \
  payments-quota -n payments-dev

kubectl --kubeconfig .lab/kubeconfig describe limitrange \
  payments-container-limits -n payments-dev
```

## Test 1: Automatic defaults

Created a temporary pod without explicit resources:

```bash
kubectl --kubeconfig .lab/kubeconfig run quota-defaults-test \
  -n payments-dev \
  --image=payments-web:0.2.0 \
  --image-pull-policy=IfNotPresent \
  --restart=Never \
  --command -- node -e 'setInterval(() => {}, 1000)'

kubectl --kubeconfig .lab/kubeconfig get pod quota-defaults-test \
  -n payments-dev \
  -o jsonpath='{.spec.containers[0].resources}{"\n"}'
```

Expected defaults: requests 100m CPU and 64Mi memory;
limits 500m CPU and 128Mi memory.

Observed namespace quota usage increased to:

- CPU requests: 400m.
- Memory requests: 320Mi.
- CPU limits: 2500m.
- Memory limits: 896Mi.
- Pods: 4.

## Test 2: Per-container maximum rejection

Submitted a pod named limitrange-rejected-test with:

- Requests: 100m CPU, 64Mi memory.
- Limits: 2 CPU, 128Mi memory.

Kubernetes rejected it because the CPU limit exceeded the
LimitRange maximum of 1 CPU per container.

## Test 3: Namespace quota rejection

While quota-defaults-test existed, submitted quota-rejected-test:

- Requests: 700m CPU, 64Mi memory.
- Limits: 1 CPU, 128Mi memory.

The container fit within the LimitRange, but its CPU request
would increase namespace requests from 400m to 1100m.
This exceeded the namespace quota of 1000m.

Kubernetes rejected the pod.

Both rejection messages were confirmed during the exercise.
Neither rejected pod was created. No CPU stress test was performed.

## Cleanup and final verification

```bash
kubectl --kubeconfig .lab/kubeconfig delete pod quota-defaults-test \
  -n payments-dev

kubectl --kubeconfig .lab/kubeconfig get pods -n payments-dev

kubectl --kubeconfig .lab/kubeconfig describe resourcequota \
  payments-quota -n payments-dev
```

All three application pods remained ready.
Quota usage returned to the starting values.

## Lessons

- ResourceQuota controls aggregate namespace resource allocations.
- LimitRange controls container resource defaults and boundaries.
- Admission rejection happens before a pod is created.
- These controls do not measure actual CPU or memory usage.
- A Deployment can be accepted while its subsequent pod creation
  is rejected; inspect controller events when troubleshooting.
- Leave quota headroom for rolling updates and additional replicas.
- Runtime CPU throttling and memory-limit enforcement are separate
  from these admission tests.
