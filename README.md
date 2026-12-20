# Application One

A Spring Boot microservice with automated CI/CD pipelines, containerization, and Kubernetes deployment via Helm.

## Table of Contents

- [About](#about)
- [Features](#features)
- [Quick Start](#quick-start)
- [Project Structure](#project-structure)
- [Workflows](#workflows)
- [Building and Testing](#building-and-testing)
- [Deployment](#deployment)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## About

Application One is a containerized Spring Boot application designed to run on Kubernetes clusters across Dev, UAT, and Production environments. The repository includes automated workflows for continuous integration, container image building, and deployment orchestration.

## Features

- **Spring Boot 3.x** — Modern Java framework with embedded Tomcat
- **Maven Build** — Reproducible builds with dependency management
- **Docker Containerization** — Multi-stage Dockerfile for optimized image size
- **Helm Charts** — Kubernetes deployment with per-environment configuration
- **Automated CI Pipeline** — Runs on every push to `feature/**`, `release/**` and `main`
- **Automated CD Pipelines** — Dev deploys automatically after CI on feature branches; UAT and Prod are manual
- **GitHub Actions** — Zero external dependencies; all CI/CD runs in GitHub
- **Health Checks** — Readiness and liveness probes for Kubernetes
- **Environment-Specific Configuration** — Dev, UAT, Prod profiles via Spring Boot

## Quick Start

### Prerequisites

- Java 17+
- Maven 3.9+
- Docker (for local image builds)
- kubectl (for Kubernetes deployment)

### Build Locally

```bash
# Clean build with tests
mvn clean package

# Run tests only
mvn -B test

# Skip tests (faster)
mvn clean package -DskipTests
```

### Run Locally

```bash
# Build and run
java -jar target/application-one-*.jar

# Run with specific profile
java -Dspring.profiles.active=dev -jar target/application-one-*.jar
```

Application starts on `http://localhost:8080`

### Docker Build

```bash
# Build image locally
docker build -t application-one:latest .

# Run container
docker run -p 8080:8080 application-one:latest
```

## Project Structure

```
application-one/
├── .github/workflows/
│   ├── ci.yml                  ← Build, test, lint chart, push image
│   ├── cd_dev.yml              ← Auto after CI on feature/**, or manual
│   ├── cd_uat.yml              ← Manual, takes image_tag
│   └── cd_prod.yml             ← Manual, takes release_tag
├── docs/PROMOTION.md        ← Step-by-step Dev → UAT → Prod guide
├── config/                     ← Release metadata (application-config.yaml,
│                                 release-config.json, services.json)
├── src/
│   ├── main/java/              ← Application source code
│   ├── main/resources/
│   │   └── application.yml
│   └── test/java/              ← Tests
├── helm/application-one/       ← Kubernetes Helm chart
│   ├── Chart.yaml
│   ├── values.yaml / values-{dev,uat,prod}.yaml
│   └── templates/              ← deployment, service, configmap, hpa, ingress
├── Dockerfile                  ← Multi-stage build, non-root runtime
├── pom.xml
└── README.md
```

## Workflows

> **Step-by-step promotion guide (Dev → UAT → Prod, rollback, troubleshooting):** see [docs/PROMOTION.md](docs/PROMOTION.md).

> **Note:** all three CD workflows deploy into a throwaway [kind](https://kind.sigs.k8s.io/)
> cluster created inside the GitHub runner. They prove the chart and image deploy
> cleanly, but nothing keeps running after the job ends. To target a real cluster,
> replace the "Create kind cluster" step with a kubeconfig/cloud login step.

### 1. CI — `.github/workflows/ci.yml`

**Triggers:** push to `feature/**`, `release/**` or `main`; or manual dispatch.

**Jobs:**

1. **Build & Test** — JDK 17, `mvn -B package` (runs tests and builds the JAR)
2. **Validate Helm Chart** — `helm lint` and `helm template` with `values-dev.yaml`
3. **Build & Push Image** — after both pass, pushes to GHCR:
   - `ghcr.io/<owner>/application-one:<full-sha>`
   - `ghcr.io/<owner>/application-one:<short-sha>` ← use this as the CD tag
   - `ghcr.io/<owner>/application-one:latest` (only from `main`)

The short SHA is printed in the run summary.

### 2. CD - Dev — `.github/workflows/cd_dev.yml`

**Triggers:**
- Automatically when CI succeeds on a `feature/**` branch (deploys that commit's short SHA)
- Manually, with input `image_tag` (e.g. `81269a6`)

Deploys to namespace `dev` with `values-dev.yaml`.

### 3. CD - UAT — `.github/workflows/cd_uat.yml`

**Trigger:** manual, with input `image_tag` (short SHA from CI).

Deploys to namespace `uat` with `values-uat.yaml`.

### 4. CD - Prod — `.github/workflows/cd_prod.yml`

**Trigger:** manual, with input `release_tag` in the form `<version>-release-<short-sha>`
(e.g. `1.0.0-release-81269a6`), produced by release automation.

The workflow validates the tag format, extracts the short SHA, and deploys image
`:<short-sha>` to namespace `prod` with `values-prod.yaml` (HPA enabled, 3–8 replicas).
On failure it prints pod descriptions and recent events.

## Building and Testing

### Run Tests

```bash
mvn -B test
```

Tests run automatically in the CI workflow on every push.

### Build JAR

```bash
mvn clean package -DskipTests
```

Output: `target/application-one-*.jar`

### Run Quality Checks (Optional)

```bash
# Run tests + code quality
mvn clean verify

# SonarQube analysis (if configured)
mvn sonar:sonar
```

## Deployment

### Helm Chart

The application includes a Helm chart for Kubernetes deployment.

**Chart Location:** `helm/application-one/`

**Values Files:**

- `values.yaml` — Base configuration
- `values-dev.yaml` — Development overrides (1 replica)
- `values-uat.yaml` — UAT overrides (2 replicas, notifications on)
- `values-prod.yaml` — Production overrides (HPA 3–8 replicas, all features on)

**Kubernetes Resources Deployed:**

- **Deployment** — Main application workload
- **Service** — ClusterIP for internal routing
- **Ingress** — External access via `application-one.example.com` (disabled by default)
- **HPA** — Auto-scale based on CPU (Prod only)
- **ConfigMap** — `environment` values and feature flags, injected into the pod via `envFrom`

### Manual Deployment

If needed, deploy directly with Helm:

```bash
# Dev
helm upgrade --install application-one helm/application-one \
  --values helm/application-one/values-dev.yaml \
  --set image.tag=abc1234 \
  -n dev --create-namespace

# UAT
helm upgrade --install application-one helm/application-one \
  --values helm/application-one/values-uat.yaml \
  --set image.tag=abc1234 \
  -n uat --create-namespace

# Prod
helm upgrade --install application-one helm/application-one \
  --values helm/application-one/values-prod.yaml \
  --set image.tag=abc1234 \
  -n prod --create-namespace
```

### Verify Deployment

```bash
# Check pods
kubectl get pods -n dev

# View logs
kubectl logs -n dev -l app.kubernetes.io/name=application-one -f

# Test endpoint
kubectl port-forward -n dev svc/application-one 8080:8080
curl http://localhost:8080/actuator/health
```

## Configuration

### Spring Boot

`src/main/resources/application.yml` sets the app name, port `8080`, and exposes
the Actuator `health` and `info` endpoints with Kubernetes probe groups
(`/actuator/health/readiness`, `/actuator/health/liveness`).

There are no profile-specific files yet; `SPRING_PROFILES_ACTIVE` is set per
environment by the Helm chart so they can be added later as `application-<env>.yml`.

### Helm

`values.yaml` holds the defaults (image, service, resources, probes, autoscaling off).
Each `values-<env>.yaml` overrides replicas, `environment` and `features`.
Everything under `environment` plus the three feature flags
(`NOTIFICATION_ENABLED`, `FRAUD_CHECK_ENABLED`, `DATABASE_CHANGE`) lands in the
ConfigMap and is exposed to the container as environment variables. Changing
them rolls the pods (checksum annotation).

Pods run as UID 1000 with a read-only root filesystem, no privilege escalation
and all capabilities dropped; `/tmp` is a writable `emptyDir`.

## Troubleshooting

### CI Workflow Fails

**Build error:**
- Check `pom.xml` syntax
- Verify Java 17 compatibility
- Review Maven dependency resolution

**Test failures:**
- Check test logs in workflow output
- Run tests locally: `mvn test`

### CD Workflow Fails

**Docker build error:**
- Verify `Dockerfile` syntax (the image builds the JAR itself in its first stage)

**GHCR push error:**
- Verify `GITHUB_TOKEN` has `write:packages` permission
- Check GitHub Container Registry is enabled

**Helm deployment error:**
- Check the "Diagnose failures" step output (prod) for `ImagePullBackOff` — usually the tag was never pushed by CI
- Validate Helm values: `helm template application-one helm/application-one/`

**Pod doesn't start:**
```bash
# Check pod status
kubectl describe pod -n dev <pod-name>

# View logs
kubectl logs -n dev <pod-name>

# Check resource requests/limits
kubectl top pods -n dev
```

### Health Check Failures

If `/actuator/health` endpoint is down:

1. Check Spring Boot Actuator is enabled in `pom.xml`
2. Verify application started (check logs)
3. Test locally: `curl http://localhost:8080/actuator/health`

## Security Considerations

- **Container Registry** — Images stored in GHCR; access controlled via GitHub token
- **Secrets** — No credentials in code or Helm values; use Kubernetes secrets
- **Image Scanning** — Not set up yet (GHCR does not scan images); consider adding Trivy or Grype to CI
- **Pod hardening** — Non-root, read-only root filesystem, capabilities dropped (see Helm configuration)

## Contributing

1. Create a `feature/...` branch from `main`
2. Push — CI runs and, if green, CD - Dev deploys the commit automatically
3. Open a pull request into `main`

## Deployment Workflow (with Release Automation)

```
1. Create release branch          release/1.0.0
        ↓
2. Push → CI runs on the release branch, pushes image :<short-sha>
        ↓
3. Release automation publishes   1.0.0-release-<short-sha>
        ↓
4. CD - UAT                       image_tag: <short-sha>
        ↓
5. UAT testing & validation
        ↓
6. CD - Prod                      release_tag: 1.0.0-release-<short-sha>
```

## License

No license file is included yet.
