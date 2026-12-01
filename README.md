# Kubernetes Prompt Portfolio

Prompts for generating and analyzing Kubernetes manifests for [go-demo-app](https://github.com/den-vasyliev/go-demo-app/tree/master/yaml), written with the Google *Prompt Engineering* whitepaper in mind (role, clear task, explicit constraints, output format) and intended for [kubectl-ai](https://github.com/GoogleCloudPlatform/kubectl-ai).

Usage: `kubectl-ai --quiet "<PROMPT>"`, then save the result to `yaml/`.

| NAME | PROMPT | DESCRIPTION | EXAMPLE |
|---|---|---|---|
| app | You are a Kubernetes expert. Generate a single Deployment named go-demo (2 replicas, image ghcr.io/den-vasyliev/go-demo-app:latest, containerPort 8080, label app=go-demo). Output only one valid YAML document, no comments. | Base Deployment | [app.yaml](yaml/app.yaml) |
| app-livenessProbe | You are a Kubernetes expert. Generate a Deployment go-demo (image ghcr.io/den-vasyliev/go-demo-app:latest, port 8080) with an HTTP GET livenessProbe on path / port 8080: initialDelaySeconds 10, periodSeconds 10, timeoutSeconds 2, failureThreshold 3. Output only YAML. | Restarts a hung container | [app-livenessProbe.yaml](yaml/app-livenessProbe.yaml) |
| app-readinessProbe | You are a Kubernetes expert. Generate a Deployment go-demo (same image, port 8080) with an HTTP GET readinessProbe on path / port 8080: initialDelaySeconds 5, periodSeconds 5, failureThreshold 3. Output only YAML. | Gates traffic until the app is ready | [app-readinessProbe.yaml](yaml/app-readinessProbe.yaml) |
| app-volumeMounts | You are a Kubernetes expert. Generate a Deployment go-demo (same image) that mounts an emptyDir volume "data" at /data and a ConfigMap volume "config" (ConfigMap go-demo-config) read-only at /etc/go-demo. Output only YAML. | Writable scratch space + read-only config | [app-volumeMounts.yaml](yaml/app-volumeMounts.yaml) |
| app-cronjob | You are a Kubernetes expert. Generate a CronJob go-demo-cleanup running every 5 minutes with busybox:1.36, concurrencyPolicy Forbid, keep 3 successful and 1 failed job, restartPolicy OnFailure, command prints the date. Output only YAML. | Scheduled maintenance task | [app-cronjob.yaml](yaml/app-cronjob.yaml) |
| app-job | You are a Kubernetes expert. Generate a one-off Job go-demo-migrate using busybox:1.36, backoffLimit 3, ttlSecondsAfterFinished 300, restartPolicy Never, simulating a migration with echo and sleep 5. Output only YAML. | Run-to-completion task | [app-job.yaml](yaml/app-job.yaml) |
| app-multicontainer | You are a Kubernetes expert. Generate a Deployment go-demo with two containers: the app (port 8080) writing to /var/log/app, and a busybox:1.36 sidecar tailing logs from the same emptyDir volume (read-only). Output only YAML. | Sidecar pattern with shared volume | [app-multicontainer.yaml](yaml/app-multicontainer.yaml) |
| app-resources | You are a Kubernetes expert. Generate a Deployment go-demo (2 replicas, same image) with resource requests cpu 100m / memory 64Mi and limits cpu 250m / memory 128Mi. Output only YAML. | Requests and limits for scheduling and QoS | [app-resources.yaml](yaml/app-resources.yaml) |
| app-secret-env | You are a Kubernetes expert. Generate a single Deployment go-demo that injects env var DB_PASSWORD from an existing Secret go-demo-secret (key DB_PASSWORD) via secretKeyRef. Output only one valid YAML document. | Secret injected as an environment variable | [app-secret-env.yaml](yaml/app-secret-env.yaml) |
| service | You are a Kubernetes expert. Generate a single ClusterIP Service named go-demo that selects pods with label app=go-demo and exposes port 80 to targetPort 8080. Output only one valid YAML document. | Service for the go-demo Deployment | [service.yaml](yaml/service.yaml) |
| secret | You are a Kubernetes expert. Generate a single Opaque Secret named go-demo-secret with stringData key DB_PASSWORD and a placeholder value. Output only one valid YAML document. | Secret used by app-secret-env | [secret.yaml](yaml/secret.yaml) |

## Analysis prompt (reusable)

> You are a Kubernetes reviewer. Analyze the manifest in `yaml/<file>`: list issues in security, reliability and resource management, ordered by severity, and propose a corrected YAML snippet for each.

## Optional: Ingress → Gateway API

Ingress is a single resource that mixes infrastructure and routing, and relies on controller-specific annotations. HTTPRoute handles only routing and is portable; the Gateway (listeners, TLS, class) is owned by the platform/infra team, while HTTPRoute is owned by application teams, which gives a clean separation of responsibilities with cross-namespace attachment controls.
