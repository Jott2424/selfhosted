# selfhosted
### A repo for all of my self hosted projects

## Stacks
| Folder | What it runs |
|---|---|
| [calibre](calibre) | Calibre + Calibre-Web — ebook library and web reader |
| [databases](databases) | Shared Postgres instances used by other stacks below |
| [datalake](datalake) | Data lake / warehouse infra (MinIO, Unity Catalog, Spark) on the R720xd |
| [envelopes](envelopes) | My own envelope-budgeting app |
| [gramps](gramps) | Gramps Web — genealogy / family tree software |
| [frigate](frigate) | Frigate — NVR with local AI object detection |
| [grafana](grafana) | Grafana — dashboards for metrics and logs |
| [home-assistant](home-assistant) | Home Assistant — home automation platform |
| [immich](immich) | Self-hosted photo/video backup |
| [loki](loki) | Loki + Alloy — log database and collector for Grafana (Vultr VPS web and mail logs) |
| [mosquitto](mosquitto) | Mosquitto — MQTT message broker |
| [movie-inventory](movie-inventory) | My own app for cataloguing my movie & show collection |
| [plex](plex) | Plex media server |
| [prefect](prefect) | Prefect — scheduler and web UI for my Python jobs |
| [prometheus](prometheus) | Prometheus — metrics database, scrapes the Vultr VPS (joshott.dev) over an SSH tunnel |
| [project_management](project_management) | Kanboard, for personal project tracking |
| [proxmox-vms](proxmox-vms) | Terraform provisioning for VMs on the R630 (Postgres + Pokémon battle simulation nodes) |
| [seaweedfs](seaweedfs) | SeaweedFS — S3-compatible object store, the MinIO replacement |
| [tailscale](tailscale) | Tailscale subnet router for remote access to the homelab LAN |
| [vault](vault) | HashiCorp Vault — secrets manager my other projects call over an API |

Each folder has its own `docker-compose.yml` and is deployed as an independent stack (mostly through Portainer on the boxes below), except `proxmox-vms`, which uses Terraform to provision the VMs themselves.

### As of November 2025, my homelab includes
- Custom Built Truenas Box
    - Used for NAS, Plex, Immich, and a variety of other selfhosted applications, including my own development projects.
    - Hardware
        - Ryzen 5 5600G
        - 32GB Ram
        - 4 Storage pools totaling 24TB
        - GTX 1070

- Dell R720xd
    - Runs proxmox to host VMs for spark, ML development & training, minio, etc.
    - Hardware
        - (2) Xeon E5-2697 V2 (12C/24T each)
        - (24) 32 GB DDR3 Ram (768 total)
        - (2) 480 GB SSD (boot - raid 1 - 120GB usable)
        - (8) 1 TB HDD (vm storage space - raid 10 - 4TB usable)

- Dell R630
    - Hardware
        - (2) Xeon E5-2697A V4 (16C/32T each)
        - (24) 32 GB DDR4 Ram (768 total)
        - (2) 480 GB SSD (boot)
        - (6) 1 TB HDD (vm storage space - raid 10 - 3TB usable)
