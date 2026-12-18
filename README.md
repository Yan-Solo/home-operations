# home-operations

Single-node Talos cluster in the garage, managed entirely from this repo with Flux.

| Layer | Tool |
|---|---|
| OS + Kubernetes | [Talos Linux](https://www.talos.dev) 1.14, config rendered by [talhelper](https://budimanjojo.github.io/talhelper) |
| Network | [Cilium](https://cilium.io) (no kube-proxy; L2 announcements give LoadBalancer IPs on the LAN, like MetalLB did) |
| DNS | CoreDNS via Helm: inside the cluster `*.sunnyvale.be` resolves straight to the gateway |
| Ingress | [Envoy Gateway](https://gateway.envoyproxy.io) (Gateway API) + cert-manager wildcard cert (Cloudflare DNS-01) |
| GitOps | [Flux](https://fluxcd.io) through the [Flux Operator](https://fluxoperator.dev), web UI at flux.sunnyvale.be |
| Secrets | [External Secrets](https://external-secrets.io) + [Bitwarden Secrets Manager](https://bitwarden.com/products/secrets-manager/) (free plan) |
| Login (SSO) | [Pocket ID](https://pocket-id.org) (passkeys): own OIDC for Grafana/Flux, gateway-level OIDC for apps without auth |
| Storage | [OpenEBS LocalPV](https://openebs.io): `local-ssd` (default) and `local-hdd`; static volumes with fixed paths for media and photos on the HDD |
| Databases | [CloudNativePG](https://cloudnative-pg.io) + barman-cloud plugin (WAL archiving to S3 storage) |
| Backups | [VolSync](https://volsync.readthedocs.io) (restic → Backblaze B2, EU Central), nightly |
| Observability | LGTM: Loki, Grafana, Tempo, Mimir; Alloy collects (Fluent Bit forwards Talos' own logs) |
| Updates | Renovate (presets from [home-operations](https://github.com/home-operations/renovate-presets)), CI renders every PR with [flate](https://github.com/home-operations/flate) |

## Layout

```
talos/                          talconfig.yaml + patches -> machine config (talos/clusterconfig, gitignored)
bootstrap/helmfile.yaml.gotmpl  the 5 releases Flux needs to start (Cilium, CoreDNS, CRDs, Flux)
kubernetes/
  flux/cluster/                 entrypoint Flux syncs; cluster-settings.yaml holds account IDs
  components/volsync            "give this app a backed-up PVC"
  components/oidc               "put a Pocket ID login in front of this route"
  apps/<namespace>/<app>/       ks.yaml + app/: one Flux Kustomization per app
.taskfiles/                     task talos:*, bootstrap:*, volsync:*
```

Adding an app: copy an existing folder (for example `kubernetes/apps/media/bazarr`), rename it, and add it to its namespace's `kustomization.yaml`. For a backed-up PVC add the `volsync` component. For a login in front, add the `oidc` component and its callback URL in Pocket ID.

## Tooling

```sh
curl https://mise.run | sh     # once; then in this directory:
mise trust && mise install     # talosctl, talhelper, kubectl, helm, helmfile, flux, task, bws, flate, ...
cp .env.example .env           # fill in the Bitwarden tokens
task                           # list all tasks
```

---

## One-time preparation (before touching the server)

### 1. Accounts

**Bitwarden Secrets Manager** (free plan, separate from your password vault):
1. Bitwarden web vault → product switcher → **Secrets Manager** → create a free organization.
2. Create a project (any name, e.g. `home-operations`; only its ID is used) and two machine accounts with access to it: `workstation` with *read & write* (it stores the Talos secrets), and `cluster` with *read* only (External Secrets only reads).
3. Create an access token for each. Put them in `.env` (`BWS_CLUSTER_ACCESS_TOKEN`, `BWS_ACCESS_TOKEN`) together with `BWS_PROJECT_ID`.
4. Put the organization ID and project ID in `kubernetes/flux/cluster/cluster-settings.yaml`. If your account is on bitwarden.eu, change the two URLs there as well.

**Backup bucket** (Backblaze B2): create the account with **EU Central** selected at sign-up (the region reportedly can't be changed later), then a private bucket and an application key limited to that bucket. Put the bucket name in `cluster-settings.yaml`, and check `S3_ENDPOINT` and `S3_REGION` there against the endpoint on the bucket's page. Set the bucket's lifecycle rule to *Keep prior versions for this number of days*, with **30** days: B2 keeps deleted files as hidden versions, so this makes a delete undoable for 30 days (also one by a compromised cluster) while the snapshots restic prunes and the WAL files CNPG expires still stop being billed afterwards. It only protects you if the cluster's key can't permanently delete a version, so try that with the key before relying on it.

**Cloudflare**: create an API token from the *Edit zone DNS* template, add the permission *Zone → Zone → Read*, and scope it to `sunnyvale.be`. It replaces the global API key you used before.

**GitHub**: push this repo to `github.com/Yan-Solo/home-operations`, or change `sync.url` in `kubernetes/apps/flux-system/flux-instance/app/helm/values.yaml`. **Make the repo public before `task bootstrap:apps`**: Flux pulls it over HTTPS without credentials (nothing secret is committed; secrets live in Bitwarden). Install the [Renovate app](https://github.com/apps/renovate) on it. For barpath, create a fine-grained token with read-only *Contents* access to `barpath-coach/platform`.

### 2. Secrets in Bitwarden Secrets Manager

Create these secrets in that project. The **name** must match exactly.

| Name | Value |
|---|---|
| `cloudflare-api-token` | the Cloudflare API token |
| `s3-access-key-id` | access key ID for the backup bucket |
| `s3-secret-access-key` | secret access key for the backup bucket |
| `volsync-restic-password` | `openssl rand -base64 32` (**also save it in your password vault**: without it the backups are unreadable) |
| `pocket-id-encryption-key` | `openssl rand -base64 32` |
| `barpath-github-token` | the GitHub token for barpath |
| `omniroute-storage-encryption-key` / `omniroute-api-key-secret` | `openssl rand -hex 32` each (**also save them in your password vault**: changing them makes OmniRoute's stored provider keys and issued gateway keys unusable) |
| `omniroute-jwt-secret` | `openssl rand -base64 48` |
| `omniroute-initial-password` | password for OmniRoute's own dashboard login |
| `open-webui-secret-key` | `openssl rand -base64 32` |
| `searxng-secret-key` | `openssl rand -hex 32` |
| `n8n-sandbox-api-key` / `n8n-sandbox-runner-registration-token` / `n8n-sandbox-runner-api-key` | `openssl rand -hex 32` each |
| `n8n-encryption-key` | `openssl rand -base64 32` (**also save it in your password vault**: without it the credentials n8n stored are unreadable) |
| `ntfy-admin-password-hash` | bcrypt hash of the password you log in to ntfy with (user `admin`): `podman run --rm -it docker.io/binwiederhier/ntfy user hash` |
| `ntfy-publisher-password-hash` | bcrypt hash of any random password (the `publisher` user only uses its token), same command |
| `ntfy-publisher-token` | `podman run --rm docker.io/binwiederhier/ntfy token generate`; apps publish to ntfy with it |
| `open-webui-omniroute-api-key` | after OmniRoute is up: a gateway key from its dashboard; use `placeholder` for now |
| `n8n-omniroute-api-key` | same, a separate gateway key for the n8n Assistant |
| `sonarr-api-key` / `radarr-api-key` | after Sonarr/Radarr are up: their API key (Settings → General), read by Recyclarr; use `placeholder` for now |
| `frigate-tapo-username` / `frigate-tapo-password` | the Tapo C200's *Camera Account* (Tapo app → camera → Settings → Advanced settings → Camera Account) |
| `gateway-oidc-client-id` / `gateway-oidc-client-secret` | after Pocket ID is up (see below); use `placeholder` for now |
| `grafana-oidc-client-id` / `grafana-oidc-client-secret` | same |
| `flux-oidc-client-id` / `flux-oidc-client-secret` | same |
| `open-webui-oidc-client-id` / `open-webui-oidc-client-secret` | same |
| `gameplane-oidc-client-id` / `gameplane-oidc-client-secret` | same |
| `immich-oidc-client-id` / `immich-oidc-client-secret` | same |
| `talos-secrets` | created by `task talos:secrets:init` |

Then run `task talos:secrets:init BWS_PROJECT_ID=<id>`. It generates the Talos cluster secrets and stores them in Bitwarden, so a lost laptop never locks you out of the cluster.

`task bootstrap:check` tells you what's still missing: unfilled settings, a repo Flux can't read, unpushed commits, or a secret that isn't in Bitwarden yet. `task bootstrap:apps` runs it first.

---

## Day 2

- **Updates**: Renovate opens PRs, CI renders them, and minor/patch versions automerge. Talos and Kubernetes are never automerged: merge the PR, then `task talos:upgrade-node` or `task talos:upgrade-k8s`.
- **Config changes to the node**: edit `talos/`, check with `task talos:diff`, then `task talos:apply`. For a risky network change, first run `task talos:apply MODE=try`: it applies the change for one minute and then always rolls back, so a mistake doesn't send you to the garage. If the node stayed reachable, run `task talos:apply` to keep it.
- **See what the node is doing**: `task talos:dashboard`, or Grafana → *Node Exporter Full*.
- **Restore an app**: `task volsync:restore APP=home-assistant NS=home-automation`. Add `PREVIOUS=1` (skip the newest snapshot) or `AS_OF=<RFC 3339 time>` to go further back; `task --summary volsync:restore` explains both.
- **Render locally like CI**: `task validate`.

### Pocket ID clients

Every login goes through an OIDC client in Pocket ID, restricted to the `admins` group. Pocket ID's own data is backed up like any app, so a rebuild brings these back; only on a truly fresh start do you create them again:

| Client | Callback URL(s) | Bitwarden secrets |
|---|---|---|
| `flux` | `https://flux.sunnyvale.be/oauth2/callback` | `flux-oidc-client-*` |
| `grafana` | `https://grafana.sunnyvale.be/login/generic_oauth` | `grafana-oidc-client-*` |
| `gameplane` | `https://gameplane.sunnyvale.be/auth/oidc/helm/callback` | `gameplane-oidc-client-*` |
| `immich` | `https://immich.sunnyvale.be/auth/login`, `https://immich.sunnyvale.be/user-settings`, `app.immich:///oauth-callback` | `immich-oidc-client-*` |
| `open-webui` | `https://chat.sunnyvale.be/oauth/oidc/callback` | `open-webui-oidc-client-*` |
| `gateway` | `https://{sonarr,radarr,prowlarr,bazarr,sabnzbd,qbit,shelfmark,zigbee2mqtt,frigate,hubble,home-assistant,omniroute,n8n}.sunnyvale.be/oauth2/callback` (one line each) | `gateway-oidc-client-*` |

After changing a client's secret in Bitwarden, run `task reconcile`. External Secrets picks up new values within an hour; `kubectl annotate es -A --all force-sync=$(date +%s) --overwrite` makes it immediate.

### Rebuild from scratch (new disk, reinstall, ...)

The HDD keeps media and photos. Everything on the SSDs comes back from git and the backup bucket. If the HDD itself was lost, the photos come back from their own backup: `task volsync:restore APP=immich-library NS=media PVC=pictures KS=immich` (media is downloaded again).

1. **Install Talos.** If a disk was replaced, put its serial in `talos/talconfig.yaml` (OS SSD) or `talos/patches/node/volumes.yaml` (storage SSD, HDD). Unplug the data disks so the installer can only see the OS disk.
   ```sh
   task talos:genconfig
   talhelper genurl image --config-file talos/talconfig.yaml --env-file talos/talenv.yaml  # ISO URL with the amdgpu, amd-ucode, realtek-firmware and kata-containers extensions
   ```
   Write the ISO to a USB stick and boot the server from it. The console shows its DHCP IP.
   ```sh
   task talos:disks IP=<dhcp-ip>        # double-check the serials, and that there's one physical NIC (the static IP uses `physical: true`)
   task talos:install IP=<dhcp-ip>      # installs to the OS disk and reboots onto 192.168.0.50
   ```
   Shut down, plug the data disks back in, and boot:
   ```sh
   talosctl -n 192.168.0.50 get volumestatus   # u-ssd and u-hdd must be "ready"
   # Talos only creates a volume on free space. If a *new* disk stays "waiting" because it still
   # has old partitions, wipe it (check the device name with `talosctl get disks`):
   #   talosctl -n 192.168.0.50 wipe disk sdX
   task talos:bootstrap                 # starts etcd, writes ./kubeconfig
   task bootstrap:apps                  # Cilium, CoreDNS, Flux; Flux deploys the rest
   flux get ks -A --watch
   ```
   Every app starts with an empty volume, Pocket ID too: until step 2 restores it, anyone who reaches https://id.sunnyvale.be/setup can become admin. Turn off the modem's 80/443 forward (to `192.168.0.60`) until then.
2. **App data**: as soon as Flux is green, note the time and restore everything from before the rebuild:
   ```sh
   task volsync:restore-all AS_OF=2026-11-01T12:00:00Z   # a moment before you wiped the old install
   ```
   Do this the same day: the 03:00 backup saves the empty volumes as the newest snapshot. Nothing is lost if you're late (7 daily, 4 weekly and 3 monthly snapshots are kept); `AS_OF` simply skips past the empty ones.
3. **Databases** (Immich, barpath): a new cluster can't archive into a folder that already holds backups, so it recovers from the old folder and writes to a new one. In the app's `database.yaml`, replace `bootstrap.initdb` and bump `serverName`:
   ```yaml
   spec:
     bootstrap:
       recovery:
         source: previous
     externalClusters:
       - name: previous
         plugin:
           name: barman-cloud.cloudnative-pg.io
           parameters:
             barmanObjectName: immich-postgresql
             serverName: immich-postgresql-v1   # the folder the old cluster wrote to
     plugins:
       - name: barman-cloud.cloudnative-pg.io
         isWALArchiver: true
         parameters:
           barmanObjectName: immich-postgresql
           serverName: immich-postgresql-v2     # new, empty folder
   ```
   If the cluster already started empty, delete it (`kubectl -n media delete cluster immich-postgresql`) and let Flux recreate it. Once it's running you can leave `recovery` in place; it only runs when the cluster is created. See the [barman-cloud plugin docs](https://cloudnative-pg.io/plugin-barman-cloud/docs/usage/#restoring-a-cluster).
