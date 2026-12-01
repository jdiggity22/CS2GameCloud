[![Docker Image CI](https://github.com/jdiggity22/CS2GameCloud/actions/workflows/docker-image.yml/badge.svg)](https://github.com/jdiggity22/CS2GameCloud/actions/workflows/docker-image.yml)

# CS2GameCloud

A simple static web app served by nginx, packaged as a container.

## Run locally

```bash
# macOS only: start the Podman VM first
podman machine start

podman build --format docker -t cs2gamecloud .
podman run --rm -p 8080:8080 cs2gamecloud
```

Open http://localhost:8080.

`--format docker` is needed so the `HEALTHCHECK` in the Dockerfile is kept (Podman's default OCI format ignores it).

## Push to a container registry

```bash
# Log in (use your registry host, e.g. docker.io, ghcr.io, quay.io)
podman login <registry>

podman tag cs2gamecloud <registry>/<namespace>/cs2gamecloud:latest
podman push <registry>/<namespace>/cs2gamecloud:latest
```

For Apple Silicon building for amd64 servers:

```bash
podman build --platform linux/amd64 --format docker -t <registry>/<namespace>/cs2gamecloud:latest .
podman push <registry>/<namespace>/cs2gamecloud:latest
```

