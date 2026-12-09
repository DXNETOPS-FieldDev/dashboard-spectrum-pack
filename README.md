# Spectrum Operational Reports Pack

Operational reports for DX NetOps Spectrum (alarms, availability and outages, events, assets and ports, services), queried live from the Spectrum reporting MySQL database.

> **Generated repository.** This repo is built by [netops-dashboard-factory](https://github.com/DXNETOPS-FieldDev/netops-dashboard-factory) from curated dashboards in netops-dashboard-studio. Do not edit it directly — changes are overwritten on the next release. Open an issue instead.

**Version:** 1.0.4 · **Targets:** enterprise, portal · **Technologies:** spectrum, mysql

## Dashboards

| Dashboard | Screenshot | Description |
|---|---|---|
| [Operational Reports — Home](docs/spectrum-home.md) | [View](docs/Dashboard-Gallery.md#spectrum-home) |  |
| [Alarm Log](docs/spectrum-alarm-log.md) | [View](docs/Dashboard-Gallery.md#spectrum-alarm-log) |  |
| [Top-N Most Common Alarms](docs/spectrum-top-alarms.md) | [View](docs/Dashboard-Gallery.md#spectrum-top-alarms) |  |
| [Top-N Devices & Models with Most Alarms](docs/spectrum-alarm-top-devices.md) | [View](docs/Dashboard-Gallery.md#spectrum-alarm-top-devices) |  |
| [Alarm Count Trend](docs/spectrum-alarm-count-trend.md) | [View](docs/Dashboard-Gallery.md#spectrum-alarm-count-trend) |  |
| [Alarm Activity by User](docs/spectrum-alarm-activity.md) | [View](docs/Dashboard-Gallery.md#spectrum-alarm-activity) | Lists the operator logins of everyone who acted on alarms in the window. The one personal login is **blurred**; the rest are service accounts. |
| [Alarm Mean Time to Respond](docs/spectrum-alarm-mttr.md) | [View](docs/Dashboard-Gallery.md#spectrum-alarm-mttr) |  |
| [Device Availability](docs/spectrum-availability.md) | [View](docs/Dashboard-Gallery.md#spectrum-availability) |  |
| [Availability (Business Hours)](docs/spectrum-availability-bizhours.md) | [View](docs/Dashboard-Gallery.md#spectrum-availability-bizhours) |  |
| [Availability by Class & Vendor](docs/spectrum-availability-class-vendor.md) | [View](docs/Dashboard-Gallery.md#spectrum-availability-class-vendor) |  |
| [Outage Log](docs/spectrum-outage-log.md) | [View](docs/Dashboard-Gallery.md#spectrum-outage-log) |  |
| [Event Log & Top-N Events](docs/spectrum-event-log.md) | [View](docs/Dashboard-Gallery.md#spectrum-event-log) | Captured at 24h. This report has an inherited range limit: 24h and 7d render, 30d and beyond break over the ~23M-row event table. |
| [Current Assets](docs/spectrum-current-assets.md) | [View](docs/Dashboard-Gallery.md#spectrum-current-assets) |  |
| [Current Assets (Detailed / Customizable)](docs/spectrum-assets-customizable.md) | [View](docs/Dashboard-Gallery.md#spectrum-assets-customizable) |  |
| [Current Chassis-based Assets](docs/spectrum-chassis-assets.md) | [View](docs/Dashboard-Gallery.md#spectrum-chassis-assets) |  |
| [Current Ports](docs/spectrum-current-ports.md) | [View](docs/Dashboard-Gallery.md#spectrum-current-ports) |  |
| [Current Ports — Capacity & Idle](docs/spectrum-current-ports-capacity.md) | [View](docs/Dashboard-Gallery.md#spectrum-current-ports-capacity) |  |
| [Current Port Assets (Customizable)](docs/spectrum-port-assets-customizable.md) | [View](docs/Dashboard-Gallery.md#spectrum-port-assets-customizable) |  |
| [Detailed Change Management](docs/spectrum-change-management.md) | [View](docs/Dashboard-Gallery.md#spectrum-change-management) | Captured over Last 90 days, which holds one removed device. Its *By* column shows an operator login, which is **blurred**. |
| [Service Summary & Inventory](docs/spectrum-service-summary.md) | [View](docs/Dashboard-Gallery.md#spectrum-service-summary) |  |
| [Service Availability & Health](docs/spectrum-service-availability.md) | [View](docs/Dashboard-Gallery.md#spectrum-service-availability) | Captured over Last 1 year. *Top 10 Worst Performing Services* reads "No data": it ranks health state "Down", and Prod holds no such outages. |
| [Service Detail](docs/spectrum-service-detail.md) | [View](docs/Dashboard-Gallery.md#spectrum-service-detail) |  |
| [Customer Detail](docs/spectrum-customer-detail.md) | [View](docs/Dashboard-Gallery.md#spectrum-customer-detail) |  |
| [Device Detail](docs/spectrum-device-detail.md) | [View](docs/Dashboard-Gallery.md#spectrum-device-detail) | A drill-down hub; captured on **FlexVNF-002-Seattle** with subcomponents on, over 30 days. *Outages* reads "No data" because that device has none (availability 100%). |
| [Alarm Detail](docs/spectrum-alarm-detail.md) | [View](docs/Dashboard-Gallery.md#spectrum-alarm-detail) | A drill-down that is empty until an alarm is chosen; captured with a real alarm id passed in. |

Each dashboard links to its guide in [`docs/`](docs/); the importable JSON is in [`dashboards/`](dashboards/).

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** MySQL (`mysql`), built into Grafana
- **Datasource `${DS_SPECTRUM_MYSQL}`** — Spectrum Reporting: MySQL datasource for the DX NetOps Spectrum reporting database (`reporting`), with read access to its tables.

## Verified with

| Component | NetOps Portal (embedded Grafana) | Enterprise Grafana |
|---|---|---|
| Pack | 1.0.4 | 1.0.4 |
| DX NetOps | 25.4.12 | 25.4.12 |
| Grafana | 12.4.2 | 12.4.12 |
| MySQL plugin (`mysql`) | 12.4.2 | 12.4.11 |

Verified:

- **NetOps Portal (embedded Grafana)** (2026-12-09): install, rendering, data, links between dashboards, drill-down to Performance Center, embedded view and re-install.
- **Enterprise Grafana** (2026-12-09): install with deploy.py, rendering, data, links between dashboards, drill-down to Performance Center and re-install.

## Known limitations

- Event Log & Top-N Events renders at 24 hours and 7 days but fails at 30 days or more, because the event table is very large (about 23 million rows on the system it was tested on). Keep its time range at 7 days or less.
- Alarm Detail opened on its own, with no alarm chosen, shows the most recently raised alarm. Open it from the Alarm Log to see a particular alarm.
- Device Detail is a drill-down hub. Opened on its own it shows the alphabetically first device.
- Service Availability & Health ranks outages in health state 1 by default. If your system has none, widen the health-state filter.
- The six SLA reports of the earlier Operational Reports (SLA Detail, Summary, Status and Inventory, by SLA or by customer) are not in this pack. The tables they read (`sm_slaperiods`, `sm_guaranteeperiods`) are empty unless the Spectrum SLA engine has run, so there was nothing to report on. Service Summary & Inventory and Service Availability & Health cover availability by service and customer instead.
- Alarm Noise Reduction is not in this pack. It is output of an AIOps / correlation layer, not data in the Spectrum reporting database.

## Create the datasource

Do this once per Grafana, before installing. If your Grafana already has a datasource of the right type that reaches the same system, skip it and use that one.

1. Open the Grafana you are installing into: for Enterprise Grafana its own address; for NetOps Portal the embedded Grafana (Performance → Grafana Dashboards).
2. Go to Connections → Data sources → Add new data source.
3. Choose the type named below, enter the settings, then Save & test.
4. The name is yours to choose. The installer picks the only matching datasource, or asks which one.

### Spectrum Reporting (`${DS_SPECTRUM_MYSQL}`)

Type: **MySQL** (built into Grafana).

| Setting | Value |
|---|---|
| Host URL | `<spectrum-reporting-host>:3306` |
| Database name | `reporting` |
| Username / Password | a database user with `SELECT` on the `reporting` database |
| TLS / SSL mode | as your database requires |

- This is the Spectrum reporting database, named `reporting`, which is the one the pack's description refers to.
- A read-only user is enough, and the better choice: the dashboards only read.
- If your Grafana has more than one MySQL datasource, the installer asks which one to use (`--datasource "<name>"`).

## Install

Download the latest release zip (or clone this repo), then follow the steps for your target.

**Keep every dashboard's UID unchanged.** Grafana addresses a dashboard by its UID, and every link from one dashboard to another
(drill-downs included) uses that UID; Grafana has no variable for another dashboard's UID, so a changed UID breaks
the links. Both installers below keep the UIDs. If you import by hand, leave the UID field on Grafana's import screen
as it is. Datasources are different: they are chosen per install through the `${DS_*}` inputs.

### Enterprise Grafana

Needs a MySQL datasource for Spectrum Reporting, and a Grafana service-account token (or a user) with Editor or Admin rights.
Python 3.9+, no extra packages.

```sh
python3 deploy/deploy.py
```

It asks for the Grafana address (the host is enough: `https://grafana.example.com`) and a token, or a user and
password if you press Enter at the token. It checks Grafana, the plugin and the datasource, and stops with a plain
message if anything is wrong, before it changes anything. Then it installs. Re-running is safe: folders are reused
and dashboards are updated in place.

When the Grafana has exactly one matching datasource the installer picks it. Options:

- `--dry-run`: show the plan and change nothing. `--check`: check only.
- `--datasource "<name>"`: use this datasource when more than one fits.
- `--insecure`: skip TLS verification (a self-signed certificate). Or set `SSL_CERT_FILE` to your CA bundle.

To run it without questions, set `GRAFANA_URL` and `GRAFANA_SERVICE_ACCOUNT_TOKEN` (or `GRAFANA_USER` and
`GRAFANA_PASSWORD`) first. The folder tree comes from `deploy/folder-map.json`.

Manual alternative: Grafana UI → Dashboards → New → Import → upload a file from `dashboards/`. Grafana
prompts for each `${DS_*}` input. Keep the UID shown on that screen unchanged.

### NetOps Portal (Grafana on NODE)

The installer is included in this repository: `deploy/portal/netops-dashboard-util.sh`. It needs `bash`, `curl`
and `python3`, and network access to the Portal. Run everything from the folder you unzipped (or cloned):

```sh
# 1. The Portal connection. Edit the new file: set TARGET_TYPE=netops-grafana, PORTAL_HOST, PORTAL_USER and
#    PORTAL_PASSWORD (and PORTAL_PORT / SSO_PORT if your Portal doesn't use 8182 / 8382).
cp deploy/portal/dashboard-connection.properties.example dashboard-connection.properties

# 2. The datasource map: name the Portal datasource to map to.
cp deploy/datasource-map.example.json datasource-map.json    # edit the value

# 3. Check the connection, then install.
deploy/portal/netops-dashboard-util.sh --batch list
DATASOURCE_MAP_FILE=datasource-map.json deploy/portal/netops-dashboard-util.sh --batch import \
  deploy/folder-map.json dashboards

# 4. When you are done, end the session.
deploy/portal/netops-dashboard-util.sh logout
```

The installer reads `deploy/folder-map.json` + `dashboards/` and remaps `"${DS_SPECTRUM_MYSQL}"` using your map.
Map it to your Spectrum Reporting datasource on the Portal's Grafana; if there is none yet, create it first (see "Create the datasource" above). Re-running is safe:
dashboards are updated in place. `dashboard-connection.properties` holds your password; it is git-ignored.
Edit the existing lines of that file (don't add a second copy of a setting), and don't also export the same
`PORTAL_*` variables in your shell: the installer then stops with exit code 1 and prints nothing.
The installer's own manual is `deploy/portal/README.md`.

## Repository layout

```
pack.json                           resolved manifest (dashboards, requirements, source commit)
dashboards/<slug>.json              dashboard JSON with ${DS_*} inputs
deploy/folder-map.json              folder tree (used by deploy.py and the Portal installer)
deploy/datasource-map.example.json  datasource map template
deploy/deploy.py                    Enterprise Grafana installer
deploy/portal/                      NetOps Portal installer (netops-dashboard-util.sh), config example and manual
docs/<slug>.md                      per-dashboard guide
docs/Dashboard-Gallery.md           screenshots and descriptions
docs/screenshots/<slug>.png         dashboard screenshots
```

## License

See [LICENSE](LICENSE). `deploy/portal/` contains the NetOps Portal dashboard importer (`netops-dashboard-util`), included unmodified with its author's permission; it is not covered by the MIT License.

## Support

Open an issue on this repository.
