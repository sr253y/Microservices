# Kubernetes CKA Sample Microservice

This repo contains a simple microservice deployment for CKA practice.

## What is included

- Namespace: `cka-study`
- Deployment: `echo-api` with 3 replicas, rolling update strategy, resource requests/limits
- Service: `ClusterIP` service exposing the deployment internally
- HorizontalPodAutoscaler: scales between 3 and 6 pods on CPU utilization
- Health checks: readiness and liveness probes

Manifest file: `k8s/sample-microservice.yaml`

## Apply

```bash
kubectl apply -f k8s/sample-microservice.yaml
```

## Verify

```bash
kubectl get all -n cka-study
kubectl get hpa -n cka-study
kubectl describe deploy echo-api -n cka-study
```

## Quick CKA-style practice tasks

1. Scale deployment manually:
   ```bash
   kubectl scale deployment echo-api --replicas=5 -n cka-study
   ```
2. Perform a rolling image update:
   ```bash
   kubectl set image deploy/echo-api echo-api=ealen/echo-server:0.9.3 -n cka-study
   kubectl rollout status deploy/echo-api -n cka-study
   ```
3. Expose service locally:
   ```bash
   kubectl port-forward svc/echo-api 8080:80 -n cka-study
   curl http://127.0.0.1:8080
   ```
