# CLAUDE.md

## Project Overview

**adsb-feeder-image** (adsb.im) is a turn-key ADS-B feeder system. It builds flashable SD card images and supports app-install on existing Linux. It receives aircraft ADS-B signals via SDR hardware and feeds data to 20+ flight tracking aggregators (FlightAware, Flightradar24, ADS-B Exchange, etc.).

Protocols: ADS-B (1090 MHz), UAT (978 MHz), ACARS, VDL2, HFDL, AIS (ships), Radiosonde (weather balloons).

## Repository Layout

```
src/
  modules/adsb-feeder/filesystem/root/opt/adsb/   # Main application
    adsb-setup/                                     # Flask web app
      app.py                                        # Main Flask app (~2500+ lines)
      utils/                                        # Python modules
        data.py        # Singleton Data class (central state)
        environment.py # Env class (typed config values backed by config.json)
        config.py      # config.json / .env I/O with caching + thread locking
        paths.py       # PathConfig singleton, all paths from ADSB_BASE_DIR
        system.py      # Docker compose management, locking, background cmds
        sdr.py         # SDR device detection via lsusb
        netconfig.py   # Ultrafeeder config string generation
        other_aggregators.py  # Aggregator integrations (FA, FR24, etc.)
        agg_status.py  # Aggregator health checking
        auth.py        # Optional web auth
        flask.py       # Route registration helpers
      templates/       # Jinja2 HTML templates
    scripts/           # Shell scripts (networking, caching, etc.)
    *.yml              # Docker Compose files (per-aggregator)
    docker.image.versions  # Pinned container image tags
    bootstrap.sh       # First-boot init
    feeder-update      # OTA update script
  variants/            # Per-platform build configs (raspbian, dietpi, armbian)
  tools/               # CI/CD, app-install.sh, automated boot testing
tests/
  unit/                # Unit tests (pytest)
```

## Build & Development Commands

All commands use `uv` (preferred) or a `.venv` virtual environment.

```bash
# Linting (flake8, mypy, black, ruff)
make run-checks

# Unit tests
make run-tests

# Sync changes to a live feeder and restart
make sync-and-update HOST=<feeder-ip>

# Sync only Python code (no container updates, faster)
make sync-and-update-nocontainer HOST=<feeder-ip>

# Create venv (if not using uv)
make create-venv
```

## Code Style & Linting

- **Line length**: 130 characters (black, ruff, flake8, pylint)
- **Formatter**: black
- **Linters**: flake8, ruff, mypy
- **Ignored rules**: E501 (line length handled by black), E203, E711, E721, F541
- **Python target**: >= 3.9 (ruff targets py38)
- Config in `pyproject.toml`

## Testing

- Framework: pytest
- Tests live in `tests/unit/`
- Configurable paths via `ADSB_BASE_DIR` env var for test isolation (see `CONFIGURABLE_PATHS.md`)
- Tests use temp directories automatically (see `tests/conftest.py`)
- Run: `make run-tests` or `uv run pytest tests/unit/ -v`

## Key Architecture

- **Config system**: `config.json` (typed, thread-safe) + `.env` (for Docker Compose). The `Env` class wraps values with type safety, defaults, and auto-persistence. The `Data` singleton aggregates all `Env` instances.
- **Docker orchestration**: Fleet of containers managed via Docker Compose files. Container versions pinned in `docker.image.versions`.
- **Image building**: `src/build_dist <variant>` uses CustomPiOS to build flashable images.
- **Systemd services**: adsb-setup (Flask UI, port 1099), adsb-docker (containers), adsb-bootstrap (first boot), adsb-recovery (port 1089), adsb-hotspot (WiFi AP).

## Git Workflow

- PRs go to the `beta` branch (not `main`)
- `main` branch moves forward via fast-forward merges of `beta`
- `dev` branch is for CI pipeline testing (may be force-pushed)
