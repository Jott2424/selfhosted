# Grafana

### Dashboards for metrics and logs (Prometheus now, Loki later)

Web UI is published on host port `53030` (container port 3000). Dashboards, users, and data sources persist under `/mnt/Vault/Homelab/Portainer/Stacks/Grafana/prod/data` on the Truenas box. Sign-ups and usage reporting are turned off.

## First-time setup

Grafana runs as user `472`, so create its data folder with that owner before deploying:

```sh
mkdir -p /mnt/Vault/Homelab/Portainer/Stacks/Grafana/prod/data
chown 472:472 /mnt/Vault/Homelab/Portainer/Stacks/Grafana/prod/data
```

Deploy the stack, open `http://<host-ip>:53030`, and log in as `admin` / `admin`. Grafana makes you set a new password on first login; it is stored only in the data folder, not in this repo.

## Connecting Prometheus

**Connections → Data sources → Add data source → Prometheus**, URL `http://<truenas-ip>:59090` (the [prometheus](../prometheus) stack), then **Save & test**.

## Dashboards

**Dashboards → New → Import**, enter ID **1860** ("Node Exporter Full"), pick the Prometheus data source. The Vultr VPS shows up as instance `joshott.dev`.

The VPS runs OpenBSD, where node_exporter exposes fewer metrics than on Linux, so some panels are empty. CPU, memory, disk, filesystem, network, and load all work.
