# k8s-helm-deploy

[![Helm chart CI](https://github.com/Rabbii96/k8s-helm-deploy/actions/workflows/helm.yml/badge.svg)](https://github.com/Rabbii96/k8s-helm-deploy/actions/workflows/helm.yml)

A production-style **Helm chart** for a stateless web service, tested for real on every push: CI spins
up a Kubernetes cluster with **kind**, installs the chart, runs an in-cluster smoke test, performs a
zero-downtime upgrade, then rolls back — and tests again after each step.

The demo workload is [podinfo](https://github.com/stefanprodan/podinfo), a small Go app built for
Kubernetes demos (`/healthz`, `/readyz`, `/metrics`).

## What the chart gets right

| Concern | How |
|---|---|
| Availability | 2+ replicas, `maxUnavailable: 0` rolling updates, PodDisruptionBudget, spread across nodes |
| Health | separate liveness (`/healthz`) and readiness (`/readyz`) probes |
| Scaling | HorizontalPodAutoscaler on CPU (2→5 dev, 3→10 prod) |
| Resources | CPU/memory requests; memory limit; no CPU limit to avoid throttling |
| Security | non-root UID, read-only root filesystem, all capabilities dropped, no privilege escalation, seccomp `RuntimeDefault`, no service-account token mounted |
| Network | NetworkPolicy: only labelled client pods and the ingress controller may reach the app |
| Config | values → ConfigMap; a checksum annotation restarts pods when config changes |
| Observability | Prometheus scrape annotations |
| Environments | `values.yaml` (dev) and `values-prod.yaml` (more replicas, ingress) |

## 🐞 What the CI caught

The first pipeline run installed and tested fine, but `helm test` right after the **upgrade** got
**HTTP 503**. The rollout was "complete", yet old pods were already shutting down while the Service
still sent them traffic for a moment — exactly the dropped requests users would see during a deploy.
Fix: a `preStop` sleep (`preStopSleepSeconds`, native `sleep` hook in Kubernetes 1.30+) so a pod keeps
serving until it has been removed from the Service endpoints. The upgrade → test step now passes.
This is why the pipeline tests *after the upgrade*, not only after the first install.

## CI pipeline

1. `helm lint` with dev and prod values
2. **kubeconform**: every rendered manifest validated against the Kubernetes 1.31 schema
3. **kind** cluster → `helm install --wait`
4. `helm test`: a curl pod calls the service from inside the cluster — health, readiness, and that the configured message is really served
5. `helm upgrade` with new config → rolling restart → test again
6. `helm rollback 1` → test again

> kind's default network plugin does not enforce NetworkPolicies, so CI checks that the policy is valid,
> not that it blocks traffic. On a cluster with Calico/Cilium it is enforced.

## Run locally

```bash
kind create cluster
helm install demo charts/webapp --wait
helm test demo --logs
kubectl port-forward svc/demo-webapp 8080:80   # open http://localhost:8080
helm upgrade demo charts/webapp -f charts/webapp/values-prod.yaml --set ingress.enabled=false
```

---

By [Fazle Rabbi](https://www.linkedin.com/in/frabbii/) — SDET & DevOps engineer. AI-assisted (Claude Code), reviewed and tested before commit.
