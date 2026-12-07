# Prometheus for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Prometheus](https://prometheus.io/) — an open-source monitoring system
and time series database: it collects metrics from configured targets,
stores them locally, and provides a web UI to query, graph and alert
on them — for TerraMaster NAS devices running TOS 7.0+.

The included configuration monitors this Prometheus instance itself;
edit the configuration file inside the container to add more scrape
targets. Metrics are stored in the TOS data folder and persist across
restarts (kept for 15 days by default). Packaged from the official
Prometheus Docker image (Apache-2.0 license). No authentication is set
up by default, so do not expose the web UI beyond your local network
without putting authentication in front of it.

## Package contents

The submitted package (`prometheus-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide, Chapter 9 (Docker Development) and contains exactly four files:

| File | Description |
|---|---|
| `config.ini` | Application metadata (JSON) |
| `prometheus-fe2131art.lang` | Multilingual listing text (26 languages) |
| `prometheus-fe2131art.svg` | Application icon (original artwork, drawn for this package) |
| `docker-compose.yml` | Container orchestration (Compose Spec 3.8) |

The package runs the **official upstream Docker image**
`prom/prometheus:v3.16.0` (multi-architecture: `linux/amd64` +
`linux/arm64`), pinned to a fixed version tag. The image ships no
healthcheck of its own, so the compose adds one: a `wget` probe of
`/-/healthy` (the image is the busybox variant, so `wget` is
available).

Web UI port: **18105** (host) → 9090 (container). The container runs
as root (`user: "0:0"`) by design: the image runs as user `nobody`
and its entrypoint performs no setup step that would make the TSDB
data directory writable, so a root-owned TOS data folder would make
the container fail on first boot. Running as root is the standard
upstream way to run Prometheus in Docker and only affects file
ownership inside the mounted data folder.

## Rebuilding

`build_packages.py` rebuilds the dual-architecture packages from
`src/prometheus/` (same builder the upstream packaging used):

```sh
python3 build_packages.py [--publisher "Developer Name"]
```

The build is deterministic: rebuilding the same sources reproduces
the same sha256 for both archives.
