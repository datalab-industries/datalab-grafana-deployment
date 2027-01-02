<!-- This file was edited with the assistance of an AI model and requires human review from the contributor. -->
<div align="center">

# *datalab* Grafana

</div>

Ansible playbook that deploys the monitoring stack for the federated [*datalab*](https://datalab-org.io) instances that are part of the [*datalab-org* federation](https://github.com/datalab-org/datalab-federation).

Stack components include:

- Prometheus,
- Prometheus blackbox exporter (uptime probes),
- node-exporter (this host's own disk space, see [Grafana host disk space](#grafana-host-disk-space)),
- Loki (logs pushed by each datalab, see [Logs](#logs)),
- Grafana (with provisioned dashboards, datasources and alert rules),
- nginx + Let's Encrypt,
- fail2ban.

all on a single Ubuntu 22.04/24.04 host running Docker.

<div align="center">
<img alt="Default dashboard" src="./docs/dashboard.png" width="400" />
</div>

The monitoring itself (node-exporter, borgmatic-exporter, scrape config) is set up on the federated instances by [datalab-industries/datalab-ansible-terraform](https://github.com/datalab-industries/datalab-ansible-terraform); this repo only covers the central host that aggregates and visualises the metrics and logs.

Built and maintained by [datalab industries](https://datalab.industries).

Shared in the spirit of "useful reference" rather than reuse — the inventory, secrets, and dashboards are tailored to our deployment. You're welcome to crib from it.

## What it observes

The default dashboard surfaces a per-instance view of:

- **Backup frequency** — time since the last successful borgmatic run.
- **Upgrade frequency** — time since unattended-upgrades last succeeded on each Ubuntu host.
- **Deployments** — a table with a row per datalab reporting metrics: deployed datalab and playbook versions, time since the last deploy, running kernel, last successful upgrade, pending security updates, pending reboot and broken packages. A row with empty version columns has not been redeployed since version reporting was added to datalab-ansible-terraform.
- **Root and data filesystem usage** — free space on `/` and `/data`.
- **Memory and CPU usage** — basic node-exporter metrics.
- **Requests** — from the logs in Loki (see [Logs](#logs)), over the last hour:
  failed requests per minute and deployment (API responses with status >= 500
  plus nginx 502/504, i.e. the API was down or too slow) as stacked bars, with
  only the deployments that had failures in the legend; successful API requests
  per minute and deployment (5-minute average) in a separate panel; and a table
  with each deployment's requests, failures and failure % in the last hour,
  worst first (yellow from 0.5%, orange from 2%, red from 5%). Failures and
  successes are separate panels because one panel with ~20 deployments' worth of
  each is unreadable.

Each datalab in `grafana_datalabs` (see [Uptime monitoring](#uptime-monitoring))
also gets its own dashboard, with every query pinned to that datalab: app/API
up/down status, uptime over the selected time range, response times, HTTP status
codes, TLS certificate expiry, time since last backup, and that deployment's
disk, memory and CPU usage. A *System updates* row shows time since the last
successful unattended upgrade, pending security updates, how long a reboot has
been pending (the instances reboot automatically at 02:00), broken dpkg
packages, the running kernel and OS release, and pending/held upgrades and
kernel changes over time, and a *Deployment* row shows the deployed datalab and
playbook versions and the time since the last deploy. It is placed in the Grafana folder named by the
entry's optional `folder` key, or a folder named after the datalab if unset, so
it can be shared with that datalab's users (see
[Scoped collaborator dashboards](#scoped-collaborator-dashboards)).
These dashboards are rendered from
`ansible/roles/grafana/files/datalab-dashboard/dashboard.json`, where
`__DATALAB__` is replaced by the datalab name.

The provisioned alert rules (routed to PagerDuty) cover:

- **Backups** — fires if the last archive shrank by >1% relative to the previous day (corruption / truncation canary).
- **BackupsOverdue** — fires if no successful backup has been seen for >36 hours.
- **BackupsDeleted** — fires if the number of Borg archives drops >20% below its 14-day maximum (deleted history; also fires if the retention policy is shortened).
- **UpgradesOverdue** — fires if unattended-upgrades has not succeeded for >36 hours, or an Ubuntu host is not reporting apt metrics at all.
- **BrokenPackages** — fires if dpkg has left packages half-installed or with unmet dependencies (blocks further upgrades).
- **RebootOverdue** — fires if a reboot has been pending for >12 hours, i.e., the automatic 02:00 reboot did not happen.
- **Root fs space** — fires when `/` drops below 10% free.
- **Data disk space** — fires when `/data` drops below 5 GB free.
- **Datalab down** — fires when an app or API uptime probe has not succeeded for 30 minutes.
- **API 5xx responses** — fires when a datalab's API logs more than 10 responses with status >= 500 in 10 minutes.
- **API unhandled exception** — fires when a datalab's API logs a `critical` line, an unhandled exception, or a plain-text Python traceback (e.g. a crash at startup, before JSON logging is set up) in the last 10 minutes.
- **Grafana host disk space** — fires when this host's root filesystem has less than `grafana_host_disk_alert_bytes` (default 1 GB) available, or its node-exporter stops reporting.

## Logs

Each datalab's [Grafana Alloy](https://grafana.com/docs/alloy/) (set up by
datalab-ansible-terraform) pushes the API's JSON logs and the outer nginx's
JSON access log to Loki on this host. Loki listens only on localhost; nginx
exposes just its push endpoint, `https://<this host>/loki/api/v1/push`, behind
basic auth with **the same users and bcrypt hashes as Prometheus
remote-write** (`prometheus_user` / `prometheus_password_hash` of each
`grafana_datalabs` entry, rendered into an htpasswd file for nginx). A
datalab therefore pushes logs with the `prometheus_user` / `prometheus_password`
it already has; there are no new secrets. The rest of Loki's API is not
exposed: Grafana queries it on `localhost:3100` (data source uid `datalab-loki`).

Streams are labelled `datalab`, `instance`, `environment`, `service`
(`api` or `nginx`) and, for API lines, `level` and `kind` (`access` or
`app`). Everything else (`request_id`, `user_id`, `route`, `status`, ...) is a
JSON field, so filter on it with `| json`, e.g.

```logql
{datalab="avnos", service="api", kind="access"} | json | status >= 500
```

`request_id` is also attached as structured metadata, so a request can be
found without parsing: `{service=~"api|nginx"} | request_id="<id>"`. The nginx
stream also holds nginx's plain-text error log, so add `| __error__=""` after
`| json` in metric queries over it, or the whole query fails on those lines.

The provisioned *datalab logs* dashboard (in the `federation` folder) covers the
last 24 hours by default. It starts with the number of errors, warnings,
requests and active users, followed by the most common warnings and errors, the
failed requests (4xx and 5xx), who was active and when they were last seen (by
user ID, as the logs have no names), the requests and share of failures of each
IP address, and the log lines themselves. Click a user or an IP address to see
everything they did. The boxes at the top choose
which lines are shown:

- *Source*: the API (the default), nginx or both. Requests to the API are logged by both.
- *Show*: warnings and errors (the default), errors only, failed requests (4xx and 5xx, with or without those for pages that do not exist, which are mostly bots) or everything.
  The API logs every request at level `info`, so the first two also include any 5xx response,
  and lines that are not JSON, such as a crash at startup or nginx's error log.
- *Log search*: any text, e.g. a request ID, user ID or path.

The collapsed sections below have the busiest routes and their response times,
logins, admin actions, exports, failed block tasks and nginx errors, and a trace of every API and nginx line for one `request_id` (the API
returns it in the `X-Request-ID` header). The uptime checks made by this host's
blackbox exporter are left out. Like the Prometheus data source, Loki has no
per-user access control in OSS Grafana, and these logs contain user IDs and
client IPs, so keep this dashboard out of collaborator folders.

Each datalab's own dashboard also has a *Logs* section with the same
overview, filters and log lines. Set `logs: false` on its `grafana_datalabs`
entry to leave the section out, e.g. if the dashboard is shared with people who
should not see user IDs and client IPs.

### Retention and disk budget

The host has a single 40 GB disk, shared by the OS and Docker images (a few GB),
Prometheus, Loki and Grafana's database:

- `grafana_prometheus_retention_time` (default `1y`) and
  `grafana_prometheus_retention_size` (default `12GB`) are passed to Prometheus
  as `--storage.tsdb.retention.time/size`; whichever is hit first applies, and
  the size cap keeps Prometheus from filling the disk.
- `grafana_loki_retention` (default `120d`) is Loki's `retention_period`, applied
  by its compactor, and the longest time range of a single query. Loki has no size-based cap, so its disk use is bounded only
  by time and ingest volume. As a rough estimate, a datalab serving ~20k
  requests a day produces ~15 MB/day of API + nginx lines, which compress to a
  few MB in Loki: ~400 MB per datalab for 120 days. Check the real numbers with
  `docker system df -v` (the `loki_data` and `prometheus_data` volumes) before
  raising either retention.

Loki rejects lines older than a week, so an Alloy that has been cut off for
longer has its oldest backlog rejected (and dropped by Alloy) instead of retried.

## Grafana host disk space

Loki has no size cap (see [Retention and disk budget](#retention-and-disk-budget)),
so this host watches its own disk: a node-exporter container, listening on
`127.0.0.1:9100` with only the filesystem collector, is scraped by Prometheus
as job `grafana-host` (labelled `instance` with `server_url`, and no `datalab`).
The *Grafana host* dashboard (in the `federation` folder) shows the free and
used space of `/`, and the *Grafana host disk space* alert fires below
`grafana_host_disk_alert_bytes` (default `1000000000`, 1 GB).

The deployment dashboards and alerts must not pick this host up: the
per-datalab dashboards select on `datalab`, which it does not have, and every
other `node_*` query (the federation summary and the *Root fs space*, *Data
disk space*, *UpgradesOverdue* and *RebootOverdue* alerts) excludes
`job!="grafana-host"`. Keep that in any new federation-wide query on node
metrics.

## Uptime monitoring

The central host also probes each datalab's app and API over HTTPS every minute
using the [blackbox exporter](https://github.com/prometheus/blackbox_exporter)
(listening only on localhost), storing `probe_success`, `probe_duration_seconds`,
`probe_http_status_code` and `probe_ssl_earliest_cert_expiry` in Prometheus.
The app is probed at its web root and the API at `<api_url>/healthcheck/is_ready`.

The datalabs to monitor are set by `grafana_datalabs` in the vaulted inventory
(`make inventory` to edit it). This same list is used for both the uptime probes
and the Prometheus basic auth users that the instances remote-write with:

```yaml
grafana_prometheus_password: <plaintext, used by the Grafana datasource>
grafana_prometheus_password_hash: <bcrypt hash of the same password>
grafana_datalabs:
  - datalab: avnos  # must match the `datalab` label the instance remote-writes
    app_url: https://avnos-datalab.matgenix.com
    api_url: https://avnos-datalab-api.matgenix.com
    prometheus_user: avnos-datalab
    prometheus_password_hash: <bcrypt hash of that instance's prometheus_password>
    # folder: <name>  # optional Grafana folder for its dashboard; defaults to `datalab`
    # logs: false  # optional, leaves the logs out of its dashboard
```

Prometheus only stores bcrypt hashes, so the plaintext passwords stay in each
instance's own inventory. A hash can be generated with, e.g.,
`htpasswd -nBC 12 "" | tr -d ':\n'`.
Each `prometheus_user` becomes a basic auth user in Prometheus's `web.yml`; the
playbook refuses to deploy if `grafana_prometheus_password_hash` is unset or an
entry has a `prometheus_user` without a `prometheus_password_hash`, as an empty
user list would leave Prometheus unauthenticated.

Either URL can be omitted to only probe the other (or both, for an instance that
only writes metrics); the role default is an empty list.

The `datalab` value must be the same `datalab` label the instance already sends
(`datalab_prefix`, or `app_url` if that is unset, in datalab-ansible-terraform),
so the probe results show up next to the rest of that deployment's metrics.
To check that every deployment sending metrics also has a probe, run this in
Prometheus; it lists any `datalab` that has no probe:

```promql
group by (datalab) (up{job="node-exporter"}) unless group by (datalab) (probe_success)
```

## Scoped collaborator dashboards

Each subdirectory under `ansible/roles/grafana/files/dashboards/` becomes its own
Grafana folder (the dashboard provider uses `foldersFromFilesStructure: true`).
To give an external collaborator a view onto only their own instances, drop a
dashboard into a dedicated folder with every PromQL target pinned to specific
`datalab` instance label values, e.g. `datalab=~"instance-a|instance-b"`. This
keeps the panels scoped to a selected subset rather than the whole federation.
The generated per-datalab dashboards already follow this pattern: set an entry's
`folder` to put its dashboard alongside any hand-written ones for the same
collaborator (both providers' dashboards share a Grafana folder of the same name).

Provisioned folders are matched to existing Grafana folders **by title**. To
rename a folder without losing its permissions (e.g., `matgenix` → `avnos`),
rename it in the Grafana UI *before* deploying the renamed directory or `folder`
value; otherwise a new folder is created without the old folder's permissions,
and the old one is left behind empty.

The dashboard JSON alone does **not** enforce the access boundary — it only
controls what the panels query. In OSS Grafana there are no per-datasource
permissions (that is an Enterprise feature), so the boundary is enforced by the
user's role plus folder permissions:

1. **Org role = Viewer** for the collaborator's account. Viewers cannot open
   Explore or edit panel queries by default, so in the web interface they only
   see the pinned queries in dashboards they can access.
2. **Folder permission**: grant that user (or a team) the *View* role on their
   folder, and make sure they do not also hold a broad org-wide Viewer grant
   that would expose the other folders.

Moving collaborators to a separate Grafana organisation is planned in
[#22](https://github.com/datalab-industries/datalab-grafana-deployment/issues/22).

Both steps are done in the Grafana UI (or via a separate user/permissions
config); they are not part of this repo's file-based provisioning.

## Host security and updates

The playbook also looks after the host itself:

- **SSH**: only keys are accepted, and fail2ban blocks an address for a week after 3 failed logins in a day.
- **Network**: only nginx and SSH accept outside connections; Grafana, Prometheus, Loki and the exporters listen on localhost.
- **OS updates**: installed every night at about 01:00, followed by a reboot at 02:00 if one is needed.
  Docker itself is only updated by running `make maintenance`.
- **Certificates**: renewed daily when they are close to expiring, with the output of the last run in `~/last_ssl_renewal.txt`.
- **Container versions**: every image is pinned in a `Dockerfile` that dependabot updates. Merging an update does
  not deploy it: run `make deploy`, which rebuilds the images and checks that each container runs the committed version.
  Certbot's image is updated by `make ssl`.

## Deploying

The [`Makefile`](Makefile) wraps `ansible-playbook` with the inventory and vault
password:

- `make install-ansible` sets up a virtualenv with Ansible and the required collections,
- `make` runs the whole playbook, and `make <tag>` (e.g., `make deploy`) runs only that tag (`make list` shows them all),
- `make inventory` edits the vaulted inventory, `make vaults` picks any vault file to edit, and `make encrypt-vaults` encrypts all of them.

If [rbw](https://github.com/doy/rbw) is installed, the vault password is read
from Bitwarden by [`.vault-pass.sh`](.vault-pass.sh), which looks for an entry
named after the git remote (`datalab-industries/datalab-grafana-deployment`, then
`datalab-grafana-deployment`, then the legacy `grafana ansible`), and asks for the
password if none is found. Without rbw, `make` asks for the vault password.
