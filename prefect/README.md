# Prefect

### Scheduler and web UI for my Python jobs

- `p_prefect-server`: web UI and API at `http://192.168.1.3:54200` (container port 4200). It has no login by default, so keep it on the LAN.
- `p_prefect-runner`: a worker on the `default` work pool that runs the jobs.

Data lives under `/mnt/Vault/Homelab/Portainer/Stacks/Prefect/prod/` on the Truenas box: `server` holds Prefect's database, `runner` holds the job scripts (mounted at `/flows`).

## First-time setup

Create the `server` and `runner` folders, then deploy the stack in Portainer.

## Adding a job

The web UI can schedule a job but can't add a new script, so register each one once.

1. Copy the script into its own folder under `runner/`. It needs a function marked `@flow`.
2. Open a console on the runner container in Portainer and run:

   ```sh
   cd /flows && prefect --no-prompt deploy ./<folder>/<file>.py:<function> -n <name> -p default
   ```

3. In the web UI, open **Deployments**, pick the job and add a schedule.

The worker uses the stock Prefect image, so a script that needs extra Python packages won't run until they're installed in the container.
