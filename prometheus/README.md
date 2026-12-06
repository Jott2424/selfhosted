# Prometheus

### Metrics database: scrapes and stores time-series metrics (currently the Vultr VPS that hosts joshott.dev)

- `p_prometheus`: Prometheus, web UI/API on port `59090`. Scrapes every 30s, keeps 1 year of data.
- `p_vultr_tunnel`: holds an SSH tunnel to `node_exporter` on the Vultr VPS. Prometheus scrapes it inside the stack as `vultr-tunnel:9100`; it is not published on the host.

Config, data, and the SSH key live under `/mnt/Vault/Homelab/Portainer/Stacks/Prometheus/prod/` (`config`, `data`, `ssh`) on the Truenas box.

## How the VPS is reached

`node_exporter` on the VPS only listens on `127.0.0.1:9100`, so it isn't exposed to the internet. The tunnel logs in as the `metrics` user, whose key is locked down in `authorized_keys`:

```
restrict,port-forwarding,permitopen="127.0.0.1:9100",command="/usr/bin/false" ssh-ed25519 ...
```

That key can open a tunnel to port 9100 and nothing else: no shell, no other ports. The VPS side is documented in the [VultrServer repo](https://github.com/Jott2424/joshott.dev).

## First-time setup

Create the folders on the Truenas box:

```sh
mkdir -p /mnt/Vault/Homelab/Portainer/Stacks/Prometheus/prod/{config,data,ssh}
chown 65534:65534 /mnt/Vault/Homelab/Portainer/Stacks/Prometheus/prod/data   # Prometheus runs as nobody
```

Copy in:

| File | To |
|---|---|
| [prometheus.yml](prometheus.yml) | `prod/config/prometheus.yml` |
| [known_hosts](known_hosts) (the VPS's SSH host key) | `prod/ssh/known_hosts` |
| the tunnel private key (`~/.ssh/truenas_tunnel` on my Mac) | `prod/ssh/truenas_tunnel` |

The private key is never committed here. Lock it down so SSH accepts it, and make the config readable by Prometheus (it runs as `nobody`, so a root-only config shows up as "no such file"):

```sh
chown root:root /mnt/Vault/Homelab/Portainer/Stacks/Prometheus/prod/ssh/*
chmod 600 /mnt/Vault/Homelab/Portainer/Stacks/Prometheus/prod/ssh/truenas_tunnel
chmod 644 /mnt/Vault/Homelab/Portainer/Stacks/Prometheus/prod/config/prometheus.yml
```

Then deploy the stack in Portainer. Create the folders and files **before** the first deploy; if the stack was started first, remove the containers and redeploy (a plain restart keeps the old empty mount).

## Checking it works

- `http://<host-ip>:59090/targets`: the `vultr` and `prometheus` targets should be **UP**.
- Query `node_load1` or `node_memory_free_bytes` on the Graph page.
- If `vultr` is DOWN: `docker logs p_vultr_tunnel`. Usual causes are key permissions or a missing `known_hosts`.

After editing `prometheus.yml`, restart `p_prometheus` to reload it.
