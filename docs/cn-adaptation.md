# China Network Adaptation

Docker registry mirrors + environment validation.

## Quick Setup

```bash
# Configure CN mirrors
./scripts/cn-pull.sh
```

## CN Mirror Registries

| Upstream | CN Mirror |
|----------|-----------|
| docker.io | docker.m.daocloud.io |
| ghcr.io | ghcr.dockerproxy.com |
| gcr.io | gcr.dockerproxy.com |
| quay.io | quay.dockerproxy.com |
| k8s.gcr.io | k8s.dockerproxy.com |
