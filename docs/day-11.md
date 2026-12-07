# Day 11 · Namespace-scoped RBAC

## Goal

Create a read-only Payments identity and verify its permissions
within payments-dev and across the Reporting namespace.

## Configuration

File: platform/rbac/payments-reader.yaml

Created three resources in payments-dev:

- ServiceAccount/payments-reader: the identity.
- Role/payments-reader: permitted resources and actions.
- RoleBinding/payments-reader: grants the Role to the ServiceAccount.

The Role allows get, list, and watch on:

- Core API group: pods, services, persistentvolumeclaims.
- apps API group: deployments, replicasets, statefulsets.

No permissions were granted for Secrets, container exec, or writes.

automountServiceAccountToken is false. This prevents automatic
token mounting into pods using this account. Existing application
pods were not changed to use this ServiceAccount.

## Apply

```bash
kubectl --kubeconfig .lab/kubeconfig apply \
  -f platform/rbac/payments-reader.yaml
```

## Verify permissions

Used the administrator connection to impersonate:

system:serviceaccount:payments-dev:payments-reader

```bash
kubectl --kubeconfig .lab/kubeconfig auth can-i list pods \
  -n payments-dev \
  --as=system:serviceaccount:payments-dev:payments-reader

kubectl --kubeconfig .lab/kubeconfig auth can-i patch deployments \
  -n payments-dev \
  --as=system:serviceaccount:payments-dev:payments-reader

kubectl --kubeconfig .lab/kubeconfig auth can-i get secrets \
  -n payments-dev \
  --as=system:serviceaccount:payments-dev:payments-reader

kubectl --kubeconfig .lab/kubeconfig auth can-i create pods/exec \
  -n payments-dev \
  --as=system:serviceaccount:payments-dev:payments-reader

kubectl --kubeconfig .lab/kubeconfig auth can-i list pods \
  -n reporting-prod-demo \
  --as=system:serviceaccount:payments-dev:payments-reader
```

Results: yes for listing Payments pods; no for the other four checks.

## Actual API requests

```bash
kubectl --kubeconfig .lab/kubeconfig get pods \
  -n payments-dev \
  --as=system:serviceaccount:payments-dev:payments-reader

kubectl --kubeconfig .lab/kubeconfig get pods \
  -n reporting-prod-demo \
  --as=system:serviceaccount:payments-dev:payments-reader
```

Payments pods were listed. Reporting returned Forbidden.

No write operation was attempted; write permission was checked
with auth can-i.

## Lessons

- ServiceAccounts provide identities.
- Roles define permissions within a namespace.
- RoleBindings grant permissions to identities.
- RBAC permissions are additive; other bindings can grant more access.
- RBAC controls Kubernetes API operations.
- NetworkPolicies control pod network traffic.
- Administrator impersonation tests authorization without generating
  or sharing a ServiceAccount token.
- These tests did not exercise token-based authentication or network
  access from a pod to the Kubernetes API.
