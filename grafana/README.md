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

### Vultr server (simple): [dashboards/vultr-server.json](dashboards/vultr-server.json)

A 12-panel health view of the Vultr VPS, built only from metrics OpenBSD actually reports, so nothing is empty. Hover the (i) on any panel for a plain-language explanation of what it shows and what's normal.

- Top row: **server reachable**, uptime, CPU busy, memory used, disk used, data sent in the last 24h. Each turns yellow/red when it needs attention.
- Below: CPU, memory, network, disk space, disk activity, and load over time.

Import it: **Dashboards → New → Import → Upload dashboard JSON file**, pick `vultr-server.json`, and **Import**. Choose your Prometheus data source from the **Data source** dropdown at the top of the dashboard if it isn't already selected.

### Site traffic and mail: [dashboards/site-traffic.json](dashboards/site-traffic.json)

Web visits and mail activity for joshott.dev, from the web server and mail logs in Loki (see the [loki](../loki) stack). Needs a **Loki** data source (**Connections → Data sources → Add → Loki**, `http://<truenas-ip>:53100`). Import it the same way, and pick the Loki data source in the **Data source** dropdown.

- Headline numbers: page views, **visitors with a real browser** (IPs that also fetched `style.css`, the best signal separating people from scanners), all requests, 4xx, 5xx, data served.
- Traffic over time, replies by status code, most viewed pages, where visitors come from, and what bots probe for.
- Mail: delivered, sent, problems, over time, plus the recent mail log.

Most requests to a public server are bots (over half here are 404s for WordPress/router/`.env` probes). The dashboard separates them as well as the logs allow, and each panel's (i) explains what it counts. Only Loki's data is shown, so it covers the current week's web log onward (rotated `.gz` logs are archived, not loaded).

### Node Exporter Full (optional)

**Dashboards → New → Import**, enter ID **1860**, pick the Prometheus data source. It's built for Linux, so many panels are empty on this OpenBSD VPS (CPU, memory, disk, filesystem, network, and load do work). The simple dashboard above covers the same ground without the noise.

To change the simple dashboard, edit it in Grafana and use **Share → Export → Save to file** to replace the JSON here.
