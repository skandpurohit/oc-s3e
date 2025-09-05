# oc-s3e – Snake Game on OpenShift

Short overview: Snake game implemented using [Godot? JavaScript? Go?] and deployed as a cloud-native app on OpenShift.

## Features
- Playable snake game running as a containerized app
- Automatic high-score tracking with `highscore` service
- GitOps folder for deployment automation
- Cert-manager setup for TLS
- CI/CD-ready Makefile and builder setups

## Getting Started
### Prerequisites
- OpenShift CLI (`oc`)
- [Optional: GitOps tool, e.g., ArgoCD or Flux]
- Docker/Podman (if local build)

### Deployment
```bash
make build
make deploy

