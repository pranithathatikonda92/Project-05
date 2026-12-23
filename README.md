# Habit Tracker --- AWS EKS, Jenkins CI/CD, Argo CD & Monitoring

A containerized Habit Tracker application deployed on Amazon EKS using a
Jenkins CI pipeline and Argo CD GitOps delivery. The project
demonstrates application packaging, container image publishing to Amazon
ECR, Kubernetes deployment with Helm, AWS Application Load Balancer
ingress, and monitoring with Prometheus and Grafana.

> **Deployment note:** This README describes the implementation and
> validation completed for the project as of December 23, 2026. AWS
> resource names, generated load-balancer DNS names, and deployment
> details can change as the environment evolves.

## Table of Contents

-   [Architecture](#architecture)
-   [Technology Stack](#technology-stack)
-   [Application Overview](#application-overview)
-   [CI/CD and GitOps Workflow](#cicd-and-gitops-workflow)
-   [AWS and Kubernetes Deployment](#aws-and-kubernetes-deployment)
-   [Monitoring and Observability](#monitoring-and-observability)
-   [Security and Reliability](#security-and-reliability)
-   [Important Limitations](#important-limitations)
-   [Repository Layout](#repository-layout)
-   [Useful Commands](#useful-commands)
-   [Future Improvements](#future-improvements)

## Architecture

``` mermaid
flowchart TB
    Dev[Developer] --> Git[GitHub repository]
    Git --> Jenkins[Jenkins CI pipeline]
    Jenkins --> Build[Maven build and tests]
    Build --> Quality[JaCoCo coverage and SonarQube Quality Gate]
    Quality --> Docker[Build container image]
    Docker --> ECR[Amazon ECR]
    Git --> Argo[Argo CD]
    ECR --> K8s[Amazon EKS]
    Argo -->|Helm chart / GitOps sync| K8s
    User[User] --> ALB[AWS Application Load Balancer]
    ALB --> Ingress[Kubernetes Ingress]
    Ingress --> Service[Habit Tracker Service]
    Service --> Pods[Spring Boot application pods]
    Pods --> Prom[Prometheus]
    KSM[kube-state-metrics] --> Prom
    Nodes[cAdvisor / kubelet metrics] --> Prom
    ArgoMetrics[Argo CD metrics] --> Prom
    Prom --> Grafana[Grafana dashboards]
```

### Request and delivery flow

1.  Developers push application and deployment changes to GitHub.
2.  Jenkins builds the Spring Boot application, runs Maven tests,
    collects JaCoCo coverage, performs SonarQube analysis and checks the
    Quality Gate.
3.  Jenkins builds the Docker image and publishes it to Amazon ECR.
4.  Argo CD watches the Git repository and deploys the Helm chart to the
    `habit-tracker` namespace.
5.  Users access the application through an internet-facing AWS
    Application Load Balancer.
6.  Prometheus collects application, Kubernetes, node/container and Argo
    CD metrics. Grafana displays the monitoring dashboards.

## Technology Stack

  -----------------------------------------------------------------------
  Area                                Technologies
  ----------------------------------- -----------------------------------
  Application                         Java 21, Spring Boot 3.3.4

  Build and tests                     Maven, JUnit

  Code coverage and quality           JaCoCo, SonarQube, Quality Gate

  Containerization                    Docker

  Container registry                  Amazon ECR

  CI                                  Jenkins

  Cloud platform                      AWS

  Kubernetes                          Amazon EKS

  Deployment packaging                Helm

  GitOps continuous delivery          Argo CD

  Ingress and traffic routing         AWS Load Balancer Controller, AWS
                                      Application Load Balancer

  Metrics                             Prometheus, kube-state-metrics,
                                      cAdvisor, Spring Boot Actuator,
                                      Micrometer

  Dashboards                          Grafana
  -----------------------------------------------------------------------

## Application Overview

The Habit Tracker is a Spring Boot application that exposes the
habit-tracking user interface and API.

-   Application container port: `8080`
-   Kubernetes Service: `ClusterIP`, port `80` targeting container port
    `8080`
-   Application namespace: `habit-tracker`
-   Desired application replicas: `2`
-   Health endpoint used by the load balancer: `/api/habits`
-   Prometheus metrics endpoint: `/actuator/prometheus`
-   Spring Boot health endpoint: `/actuator/health`

The application is packaged as a Docker image and stored in Amazon ECR.

## CI/CD and GitOps Workflow

### Jenkins CI

The Jenkins pipeline is used for continuous integration and image
creation. The completed pipeline work includes:

-   Maven build and unit tests
-   JaCoCo test coverage reporting
-   SonarQube code analysis
-   SonarQube Quality Gate validation
-   Docker image build

The image is published to the ECR repository:

``` text
habit-tracker
```

Jenkins publishes versioned image tags in the format
`<BUILD_NUMBER>-<SHORT_GIT_COMMIT>`. Verified examples include
`8-4415311` and `6-91fd141` (the latter was used in the rollback
demonstration). The ECR repository is `habit-tracker`.

After pushing an image, Jenkins updates the image tag in
`habit-tracker/values.yaml` and commits the change to the GitHub `main`
branch. The generated deployment commit includes `[skip ci]`; Jenkins
checks for this marker and skips the pipeline for that commit to prevent
a CI loop. Argo CD then detects the Git change and synchronizes the Helm
release to EKS.

The rollback demonstration followed the same GitOps path: the Helm image
tag was changed in Git from `8-4415311` back to `6-91fd141`, committed
and pushed, and Argo CD synchronized the older image. The resulting
Deployment rollout completed with two ready application pods.

### Argo CD GitOps deployment

Argo CD manages deployment of the application from the GitHub
repository:

-   Repository: `https://github.com/pranithathatikonda92/Project-05.git`
-   Branch: `main`
-   Helm chart path: `habit-tracker`
-   Argo CD application: `habit-tracker`
-   Kubernetes namespace: `habit-tracker`

Automated sync, self-heal, and prune are enabled for the application.
The application was verified as `Synced` and `Healthy`.

The Helm chart manages the Kubernetes application resources, including
the Deployment, Service, ConfigMap, ServiceAccount and Ingress.

## AWS and Kubernetes Deployment

The application runs on an Amazon EKS cluster in the AWS `ap-south-1`
region.

  Resource                 Configuration
  ------------------------ ---------------------------
  EKS cluster              `project05-habit-cluster`
  Kubernetes namespace     `habit-tracker`
  Application Deployment   `habit-tracker`
  Application replicas     `2`
  ECR repository           `habit-tracker`
  Helm chart               `habit-tracker`
  Ingress class            `alb`
  Load balancer scheme     Internet-facing
  Target type              IP

The AWS Load Balancer Controller provisions an Application Load Balancer
from the Kubernetes Ingress. The health-check path is `/api/habits`.

The deployed application was tested through the generated ALB DNS name.
The root path and `/api/habits` returned HTTP `200` during validation.

**Current ALB address:** the AWS-generated ALB DNS name is
environment-specific. Retrieve the current address with:

``` bash
kubectl get ingress -n habit-tracker
```

No custom domain name is required for this deployment.

## Monitoring and Observability

Prometheus and Grafana are deployed in the `monitoring` namespace.
Prometheus scrapes metrics from the application and the Kubernetes
environment.

### Monitoring components

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  Prometheus                          Metrics collection and PromQL
                                      queries

  Grafana                             Dashboards and metric visualization

  kube-state-metrics                  Kubernetes object and pod-state
                                      metrics

  cAdvisor / kubelet                  Container CPU and memory metrics

  Spring Boot Actuator + Micrometer   Application health and Prometheus
                                      metrics

  Argo CD metrics                     GitOps application sync and health
                                      state
  -----------------------------------------------------------------------

The Habit Tracker exposes Prometheus metrics at:

``` text
/actuator/prometheus
```

The application scrape job discovers running Habit Tracker pods in the
`habit-tracker` namespace. Prometheus also scrapes kube-state-metrics
and the Argo CD metrics service.

### Grafana dashboard panels

The Grafana dashboard includes the following panels:

1.  **Habit Tracker Pod Status** --- pod phase, including Running,
    Pending and Failed.
2.  **Habit Tracker Pod Restarts** --- container restart count per pod.
3.  **Habit Tracker CPU Usage** --- CPU consumption per application pod.
4.  **Habit Tracker Memory Usage** --- working-set memory per
    application pod.
5.  **Habit Tracker Application Availability** --- Prometheus scrape
    availability for each replica.
6.  **Argo CD Application Health** --- application health state.
7.  **Argo CD Sync Status** --- application synchronization state.

The Argo CD metrics endpoint exposes `argocd_app_info`, including
`health_status` and `sync_status` labels. Prometheus confirmed the Habit
Tracker application as `Healthy` and `Synced` during validation.

### Useful PromQL queries

**Pod phase**

``` promql
sum by (pod, phase) (
  kube_pod_status_phase{
    namespace="habit-tracker",
    phase=~"Running|Pending|Failed"
  }
)
```

**Container restarts**

``` promql
sum by (pod) (
  kube_pod_container_status_restarts_total{
    namespace="habit-tracker"
  }
)
```

**CPU usage by pod**

``` promql
sum by (pod) (
  rate(container_cpu_usage_seconds_total{
    namespace="habit-tracker",
    container!="",
    image!=""
  }[5m])
)
```

**Memory working set by pod**

``` promql
sum by (pod) (
  container_memory_working_set_bytes{
    namespace="habit-tracker",
    container!="",
    image!=""
  }
)
```

**Application availability**

``` promql
up{job="habit-tracker"}
```

**Argo CD application information**

``` promql
argocd_app_info{name="habit-tracker"}
```

**Argo CD healthy application**

``` promql
argocd_app_info{
  name="habit-tracker",
  health_status="Healthy"
}
```

**Argo CD synced application**

``` promql
argocd_app_info{
  name="habit-tracker",
  sync_status="Synced"
}
```

### Accessing Grafana and Prometheus

The monitoring services are internal Kubernetes `ClusterIP` services.
Access them through `kubectl port-forward` rather than exposing their
dashboards publicly.

Grafana:

``` bash
kubectl port-forward -n monitoring svc/grafana 3000:80
```

Open `http://localhost:3000`.

Prometheus:

``` bash
kubectl port-forward -n monitoring svc/prometheus-server 9090:80
```

Open `http://localhost:9090`.

When running these commands from a remote EC2 administration host, use
an SSH local tunnel from your workstation to forward the corresponding
local ports. Keep the port-forward and SSH sessions running while
accessing the services.

## Security and Reliability

The application Helm configuration includes the following container and
Kubernetes security settings:

-   Runs as a non-root user (`UID/GID 999`).
-   Uses the `RuntimeDefault` seccomp profile.
-   Drops Linux capabilities.
-   Disables privilege escalation.
-   Disables automatic mounting of the ServiceAccount token.
-   Defines CPU and memory requests and limits.
-   Uses Kubernetes health probes.
-   Uses a rolling-update strategy with `maxUnavailable: 0`.

The ECR repository has image scanning on push, immutable tags and
AES-256 encryption enabled. A scan of the rollback image `6-91fd141`
completed and reported **6 critical, 16 high, 34 medium, 1 low and 4
undefined-severity findings**. These findings were not remediated as
part of this project validation. Image scanning being enabled should
therefore not be interpreted as the image being vulnerability-free.

The current container security configuration does not enable
`readOnlyRootFilesystem`; this is a possible hardening improvement.

The Grafana and Prometheus dashboards are accessed internally using port
forwarding rather than public LoadBalancer services.

## Important Limitations

-   **Application data is in memory.** Habit data is not persisted to a
    database. Data can be lost when application pods restart, and
    separate replicas do not share a common data store.
-   **Monitoring persistence is disabled.** Prometheus and Grafana
    currently use non-persistent storage. Prometheus is configured with
    a three-day retention period and a one-gigabyte retention-size
    limit. Monitoring data can be lost if the relevant pod is terminated
    or recreated.
-   **Centralized log storage is not configured.** Application logs can
    be inspected using Kubernetes commands such as `kubectl logs`, but
    Loki and Grafana Alloy are not part of the current implementation.
-   **The ALB uses its AWS-generated DNS name.** A custom domain and
    HTTPS configuration are not included in the current deployment
    description.

These limitations are documented so the current implementation is clear
and reproducible.

## Repository Layout

The repository includes the Spring Boot application and the Helm
deployment chart. The deployment chart is located at `habit-tracker/`.

A high-level view:

``` text
Project-05/
├── src/
│   ├── main/
│   └── test/
├── pom.xml
├── Dockerfile
├── Jenkinsfile
├── habit-tracker/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
└── README.md
```

The exact source and template filenames may vary as the project evolves.

## Useful Commands

### Check application resources

``` bash
kubectl get pods,svc,deploy,ingress -n habit-tracker -o wide
```

### Check Argo CD application status

``` bash
kubectl get applications -n argocd
```

### Check monitoring resources

``` bash
kubectl get pods,svc -n monitoring -o wide
```

### Check Prometheus scrape targets

With the Prometheus port-forward active:

``` bash
curl -s http://localhost:9090/api/v1/targets
```

### View application logs

``` bash
kubectl logs -n habit-tracker deployment/habit-tracker
```

### Follow application logs

``` bash
kubectl logs -n habit-tracker deployment/habit-tracker -f
```

### Check recent pod events

``` bash
kubectl get events -n habit-tracker --sort-by=.metadata.creationTimestamp
```

## Future Improvements

Possible enhancements beyond the current implementation:

-   Add a persistent database so habit data survives pod restarts and is
    shared across replicas.
-   Enable persistent storage for Prometheus and Grafana.
-   Add centralized log collection if operational requirements justify
    it.
-   Configure HTTPS and a custom domain.
-   Add alerting for application downtime, pod restarts, resource
    pressure and degraded Argo CD health.
-   Add autoscaling and load testing.

------------------------------------------------------------------------

## Project Outcome

This project demonstrates an end-to-end cloud-native deployment workflow
using AWS, Docker, Jenkins, Amazon ECR, Amazon EKS, Helm and Argo CD.
Prometheus and Grafana provide visibility into application availability,
Kubernetes pod health, container resource usage and GitOps deployment
status.
