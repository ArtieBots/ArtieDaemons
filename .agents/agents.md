# ArtieDaemons – Agent Guidelines

## Overview

`ArtieDaemons` contains the systemd units and install scripts for the host nodes
that run an Artie Kubernetes (k3s) cluster.

## Daemons

- **artie‑admind** - the k3s server (admin node) configuration and service.
- **artie‑computed** - the k3s agent (compute node) service.

## Directory Layout

- `artie-admind/` - server config, kubelet config, manifests, install/uninstall scripts.
- `artie-computed/` - agent service definition and install script.
- `docs/out-of-the-box/` - quick‑start documentation for both server and compute nodes.

## Deployment Steps

1. Run `install.sh` on the target host (admin or compute).
2. Enable the generated systemd service (`systemctl enable --now artie‑admind.service` or `artie‑computed.service`).
3. Verify the k3s cluster is up (`kubectl get nodes`).

## Development

- Scripts are Bash; keep them POSIX‑compatible.
- Service files must be placed in `/etc/systemd/system/`.
- Update the corresponding YAML manifests when adding new components.

## Contribution Guidelines

- Document any new daemon in `docs/out-of-the-box/*`.
- Ensure idempotent install/uninstall scripts.
