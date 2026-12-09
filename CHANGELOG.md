# Changelog

## 1.0.4 — 2026-12-09

- The dashboards' top-level folder is now named with a "(Pack)" suffix (for example "NetOps Flow2 (Pack)"), so pack dashboards are easy to tell from other dashboards in Grafana. The LICENSE file is now the plain MIT text, so GitHub recognizes it, and the README notes that the bundled importer is not covered by it. Nothing else changed. If you installed the previous version, the installer creates the new folder; you can delete the old, now unused folder.
- Built from netops-dashboard-studio `8f83afe`.
- Dashboards: spectrum-home, spectrum-alarm-log, spectrum-top-alarms, spectrum-alarm-top-devices, spectrum-alarm-count-trend, spectrum-alarm-activity, spectrum-alarm-mttr, spectrum-availability, spectrum-availability-bizhours, spectrum-availability-class-vendor, spectrum-outage-log, spectrum-event-log, spectrum-current-assets, spectrum-assets-customizable, spectrum-chassis-assets, spectrum-current-ports, spectrum-current-ports-capacity, spectrum-port-assets-customizable, spectrum-change-management, spectrum-service-summary, spectrum-service-availability, spectrum-service-detail, spectrum-customer-detail, spectrum-device-detail, spectrum-alarm-detail.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, MySQL 12.4.11 (2026-12-09).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, MySQL 12.4.2 (2026-12-09).

## 1.0.3 — 2026-12-09

- The pack now carries the MIT License (the license file was a placeholder). Nothing else changed: the dashboards and the installers are the same as in the previous version.
- Built from netops-dashboard-studio `8f83afe`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, MySQL 12.4.11 (2026-12-09).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, MySQL 12.4.2 (2026-12-09).

## 1.0.2 — 2026-12-09

- README only: new known limits say the old Operational Reports' SLA reports and Alarm Noise Reduction are not included, and why. The dashboards and installers are unchanged from 1.0.1.
- Built from netops-dashboard-studio `8f83afe`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, MySQL 12.4.11 (2026-12-08).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, MySQL 12.4.2 (2026-12-08).

## 1.0.1 — 2026-12-08

- The README now has a "Create the datasource" section, with the settings to enter, and tells you to keep every dashboard's UID unchanged (links between dashboards depend on it).
- Installer update: the Enterprise installer never reuses a datasource that already serves another input, and supports optional datasources (this pack has none).
- Built from netops-dashboard-studio `8f83afe`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, MySQL 12.4.11 (2026-12-08).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, MySQL 12.4.2 (2026-12-08).

## 1.0.0 — 2026-11-13

- Built from netops-dashboard-studio `8f83afe`.
- Verified on Enterprise Grafana: DX NetOps 25.4.12, Grafana 12.4.12, MySQL 12.4.11 (2026-11-13).
- Verified on NetOps Portal (embedded Grafana): DX NetOps 25.4.12, Grafana 12.4.2, MySQL 12.4.2 (2026-11-13).
