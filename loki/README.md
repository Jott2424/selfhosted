# Loki

### Log database + collector, so Grafana can search and graph logs (currently the Vultr VPS's web and mail logs)

- `p_loki`: Loki, API on port `53100` (Grafana connects here). Keeps 1 year of logs.
- `p_alloy`: Grafana Alloy, tails log files and pushes new lines to Loki. Debug UI on port `53145` shows each pipeline step and whether it's healthy.

Config and data live under `/mnt/Vault/Homelab/Portainer/Stacks/Loki/prod/` (`config`, `data`, `alloy-data`) on the Truenas box.

## Where the logs come from

A Truenas cron job pulls the VPS logs hourly into `/mnt/Vault/Homelab/Logs/Vultr/sync` (see the [VultrServer repo](https://github.com/Jott2424/joshott.dev)). Alloy mounts that folder **read-only** and follows only the live files:

| File | Loki labels |
|---|---|
| `web/access.log` | `job="httpd"`, `host="joshott.dev"`, `status="200"` etc. |
| `web/error.log` | `job="httpd_error"`, `host="joshott.dev"` |
| `mail/maillog` | `job="maillog"`, `host="joshott.dev"` |

The dated `.gz` files next to them are copies of lines Alloy has already sent, so they're skipped (reading them would count everything twice). They stay on the pool as the permanent archive.

Each line is stored with the time **from the log line**, not the time it was read, so hourly pulls still graph at the right time. Loki accepts lines up to a week old.

For the cleanest tailing, add `--inplace` to the cron job's rsync so the growing files are updated in place instead of replaced:

```
rsync -az --inplace -e "ssh ..." logpull@joshott.dev:/ /mnt/Vault/Homelab/Logs/Vultr/sync/
```

## First-time setup

```sh
P=/mnt/Vault/Homelab/Portainer/Stacks/Loki/prod
mkdir -p $P/config $P/data $P/alloy-data
chown 10001:10001 $P/data    # Loki runs as uid 10001
```

Copy [loki-config.yaml](loki-config.yaml) and [config.alloy](config.alloy) into `$P/config/`, then make them readable:

```sh
chmod 644 $P/config/*
```

Deploy the stack in Portainer (create the folders and files **before** the first deploy).

## Checking it works

- `docker logs p_loki`: no errors; `curl http://<host-ip>:53100/ready` returns `ready`.
- `http://<host-ip>:53145`: Alloy's UI. `loki.source.file.vultr` should list three targets, and every component should be healthy.

## Connecting Grafana

**Connections → Data sources → Add data source → Loki**, URL `http://<truenas-ip>:53100`, then **Save & test**.

Then **Explore**, pick the Loki data source, and try:

| What | Query |
|---|---|
| All web requests | `{job="httpd"}` |
| 404s (broken links, bots probing) | `{job="httpd", status="404"}` |
| Requests per hour | `sum(count_over_time({job="httpd"}[1h]))` |
| Top 10 pages, last 24h | ``topk(10, sum by (path) (count_over_time({job="httpd"} \| pattern `<_> <ip> - - [<_>] "<method> <path> <_>" <_>` \| method="GET" [24h])))`` |
| Top referrers, last 7 days | ``topk(10, sum by (referer) (count_over_time({job="httpd"} \| pattern `<_> "<referer>" "<_>"` \| referer!="" [7d])))`` |
| Unique visitor IPs per day | ``count(sum by (ip) (count_over_time({job="httpd"} \| pattern `<_> <ip> <_>` [1d])))`` |
| Mail delivered | `{job="maillog"} \|= "stat=Delivered"` |
| Mail rejected | `{job="maillog"} \|~ "reject\|failed"` |

Any of these can be turned into a dashboard panel with **Add to dashboard**.
