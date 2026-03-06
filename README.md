# Enterprise CI/CD Pipeline Framework

[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=github-actions&logoColor=white)](https://github.com/features/actions)
[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Tekton](https://img.shields.io/badge/Tekton-Pipelines-FD495C)](https://tekton.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Comprehensive enterprise CI/CD pipeline framework supporting GitHub Actions, Jenkins, and Tekton on Kubernetes. Implements shift-left security, multi-environment promotion gates, automated rollback, semantic versioning, and release management with full audit trail.

---

## Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│                         DEVELOPER WORKFLOW                         │
│                                                                    │
│  git push ──► PR Created ──► Code Review ──► Merge to main        │
│                                                                    │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                    CI PIPELINE                              │  │
│  │                                                             │  │
│  │  Code Quality  Security Scan   Unit Tests   Build Image     │  │
│  │  ──────────►  ────────────►  ──────────►  ────────────►    │  │
│  │  ESLint/SonarQ Trivy/Snyk    Jest/pytest   Docker+SBOM      │  │
│  │                                                             │  │
│  │  Sign Image (Cosign) ──► Push to Registry ──► SBOM attach  │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                              │                                     │
│  ┌───────────────────────────▼─────────────────────────────────┐  │
│  │                    CD PIPELINE                              │  │
│  │                                                             │  │
│  │  Deploy Dev ──► Integration Tests ──► Deploy Staging        │  │
│  │  Auto          Selenium/k6          Manual Gate             │  │
│  │                                          │                  │  │
│  │                              Deploy Prod ◄────────────────  │  │
│  │                              Canary 10% → 50% → 100%        │  │
│  └─────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────┘
```

---

## Features

- **GitHub Actions Reusable Workflows** – Shared workflow library for build, test, deploy, and release
- **Jenkins Shared Library** – Enterprise Jenkins pipelines with Groovy shared library patterns
- **Tekton Pipelines** – Cloud-native CI/CD on Kubernetes with Tekton Chains for supply chain security
- **Shift-Left Security** – SAST (SonarQube), DAST (OWASP ZAP), SCA (Snyk), container scanning (Trivy)
- **SBOM Generation** – Software Bill of Materials with Syft, attested with Cosign
- **Semantic Release** – Automated versioning and CHANGELOG generation with conventional commits
- **Multi-Environment Promotion** – Dev → Staging → Production with manual approval gates
- **Performance Testing** – k6 load testing integrated into staging pipeline
- **Rollback Automation** – Automatic rollback on failed health checks with webhook notifications
- **Self-Hosted Runners** – GitHub Actions runner controller on Kubernetes (ARC)

---

## Repository Structure

```
enterprise-cicd-pipeline-framework/
├── README.md
├── .gitignore
│
├── github-actions/
│   ├── workflows/
│   │   ├── ci.yml                    # Main CI pipeline
│   │   ├── cd-dev.yml                # Deploy to Dev
│   │   ├── cd-staging.yml            # Deploy to Staging
│   │   ├── cd-prod.yml               # Deploy to Production
│   │   ├── release.yml               # Semantic release
│   │   └── security-scan.yml         # Dedicated security pipeline
│   ├── reusable/
│   │   ├── build-push-image.yml      # Reusable: build & push
│   │   ├── run-trivy-scan.yml        # Reusable: Trivy container scan
│   │   ├── deploy-helm.yml           # Reusable: Helm deploy
│   │   └── run-k6-tests.yml          # Reusable: k6 load tests
│   └── arc/
│       └── runner-deployment.yaml    # Actions Runner Controller
│
├── jenkins/
│   ├── Jenkinsfile                   # Declarative Jenkinsfile
│   ├── shared-library/
│   │   ├── vars/
│   │   │   ├── buildImage.groovy
│   │   │   ├── deployHelm.groovy
│   │   │   ├── runSonarQube.groovy
│   │   │   └── notifySlack.groovy
│   │   └── src/
│   │       └── com/company/
│   │           └── PipelineUtils.groovy
│   └── docker/
│       └── Dockerfile.agent          # Jenkins agent container
│
├── tekton/
│   ├── tasks/
│   │   ├── git-clone.yaml
│   │   ├── build-image.yaml
│   │   ├── trivy-scan.yaml
│   │   ├── helm-deploy.yaml
│   │   └── cosign-sign.yaml
│   ├── pipelines/
│   │   ├── ci-pipeline.yaml
│   │   └── cd-pipeline.yaml
│   ├── triggers/
│   │   ├── event-listener.yaml
│   │   └── trigger-binding.yaml
│   └── chains/
│       └── chains-config.yaml        # Tekton Chains SLSA provenance
│
├── scripts/
│   ├── semantic-release.sh
│   ├── rollback.sh
│   └── k6/
│       └── load-test.js              # k6 load test script
│
└── docs/
    ├── pipeline-guide.md
    ├── security-gates.md
    ├── rollback-procedures.md
    └── onboarding-new-service.md
```

---

## Quick Start

### GitHub Actions (Recommended)

```yaml
# .github/workflows/ci.yml in your app repo
name: CI Pipeline
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  ci:
    uses: bharats487/enterprise-cicd-pipeline-framework/.github/workflows/reusable/build-push-image.yml@main
    with:
      image-name: my-service
      dockerfile: Dockerfile
    secrets: inherit
```

### Tekton on Kubernetes

```bash
# Install Tekton Pipelines
kubectl apply -f https://storage.googleapis.com/tekton-releases/pipeline/latest/release.yaml

# Install Tekton Chains (supply chain security)
kubectl apply -f https://storage.googleapis.com/tekton-releases/chains/latest/release.yaml

# Apply pipeline resources
kubectl apply -f tekton/tasks/
kubectl apply -f tekton/pipelines/
kubectl apply -f tekton/triggers/
```

---

## GitHub CLI — Create & Upload

```bash
gh repo create enterprise-cicd-pipeline-framework \
  --public \
  --description "Enterprise CI/CD framework with GitHub Actions, Jenkins, Tekton, shift-left security, SBOM, Cosign image signing, and multi-environment promotion"

gh repo edit bharats487/enterprise-cicd-pipeline-framework \
  --add-topic cicd \
  --add-topic github-actions \
  --add-topic jenkins \
  --add-topic tekton \
  --add-topic devops \
  --add-topic devsecops \
  --add-topic kubernetes \
  --add-topic automation

git init && git checkout -b main
git add . && git commit -m "feat: enterprise CI/CD pipeline framework"
git remote add origin https://github.com/bharats487/enterprise-cicd-pipeline-framework.git
git push -u origin main
```

---

## License

MIT License — see [LICENSE](LICENSE)
