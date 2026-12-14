# prometheus for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for prometheus 3.16.0-1,
packaged unmodified from the official upstream Docker image.
Official site: https://prometheus.io/
Help / documentation: https://prometheus.io/docs/
Source repository: https://github.com/fe2131-art/tos-prometheus
Publisher: fe2131-art

## Package contents

The submitted package (`prometheus-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `prometheus-fe2131art.lang`, `prometheus-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-prometheus#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-prometheus (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no automatic external calls and sends no telemetry: the shipped Prometheus config scrapes only this Prometheus instance itself (localhost:9090). If you add scrape targets, Prometheus connects only to the targets you configure. It performs no update check and calls no analytics service. Prometheus runs as an unprivileged user (1000:1000). The web UI and /api/v1 have no authentication by default, so keep port 18105 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Prometheus project.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no automatic external calls and sends no telemetry: the shipped Prometheus config scrapes only this Prometheus instance itself (localhost:9090). If you add scrape targets, Prometheus connects only to the targets you configure. It performs no update check and calls no analytics service. Prometheus runs as an unprivileged user (1000:1000). The web UI and /api/v1 have no authentication by default, so keep port 18105 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Prometheus project.
