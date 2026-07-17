# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the live `/config` directory for a running Home Assistant OS instance (Raspberry Pi 4, aarch64, HA Core 2026.7.2), not a conventional software project. There is no build, lint, or test suite — changes take effect by editing YAML/config here and reloading or restarting Home Assistant. Use the `home-assistant-best-practices` skill (installed at `.claude/skills/home-assistant-best-practices/`) whenever creating/editing automations, scripts, scenes, dashboards, helpers, or blueprints — it encodes the project's decision workflow (native constructs over templates, entity_id over device_id, safe-refactoring impact analysis, etc.) in more detail than is repeated here.

This is a brand-new build-out started after a multi-year break — not a migration. The user's previous, much more extensive Home Assistant setup lives at [jonesy-cat/homeassistant-config](https://github.com/jonesy-cat/homeassistant-config) (currently returns 404 over plain fetch — likely private) and is being used as a *feature reference* while specific pieces get rebuilt here. Treat it as inspiration for scope/intent only: **do not port its patterns wholesale** — implement new automations/dashboards using current best practices (see the skill above), not whatever conventions the old repo used years ago.

Location/units for context: `America/Los_Angeles`, US customary units, USD, country US.

## Config model: most state lives in `.storage/`, not YAML

Home Assistant here is almost entirely UI/config-flow managed:

- `configuration.yaml` is minimal — just `default_config`, a themes include, and `!include` points for `automations.yaml` / `scripts.yaml` / `scenes.yaml`.
- Those included YAML files are effectively empty. Automations, scripts, scenes, dashboards (Lovelace), entity registry, device registry, areas, integrations/config entries, and users all live as JSON in `.storage/` (e.g. `core.config_entries`, `core.entity_registry`, `core.device_registry`, `lovelace_dashboards`, `hacs.*`).
- **`.storage/`, `.cloud/`, `secrets.yaml`, `*.db*`, `deps/`, and `custom_components/` are all gitignored.** Git history will not reflect integration, automation, or dashboard state — inspect the live files directly to understand current config. Only `configuration.yaml`, `automations.yaml`/`scripts.yaml`/`scenes.yaml`, and `blueprints/` are actually tracked.
- `custom_components/` holds third-party integrations installed via HACS or manually (not authored in this repo) — treat as vendored/read-only unless the user is specifically debugging one of them.

## Validating and applying changes

The `ha` CLI (Supervisor CLI, already on PATH) is how config changes get validated and applied — always confirm with the user before running anything that restarts or reloads the live instance:

- `ha core check` — validate `configuration.yaml` and includes before applying.
- `ha core restart` — restart Core to pick up YAML changes (UI-managed changes in `.storage/` don't need this).
- `ha core info` — quick status (version, arch, image).

## Installed integrations / device landscape

Useful context when reasoning about automations or entity naming:

- **Lighting**: WiZ bulbs/sockets (per-room groups: Bedroom, Living Room, Hall, Bathroom, Office, plus an "All Lights" / "All RGB Lights" umbrella group).
- **Media**: Sonos, go2rtc, Radio Browser.
- **Presence/security**: iCloud (device presence), Reolink (camera), Bluetooth, mobile_app (companion app).
- **Other devices**: Roomba, Matter, Raspberry Pi hardware sensors, UPnP router.
- **Custom components** (`custom_components/`, HACS or manual install): HACS itself, Flightradar24, `mcp_server_http_transport` (exposes this HA instance over MCP — likely how Claude Code/Claude Desktop connects to it), `oidc_provider`.
- **Cloud**: Home Assistant Cloud (Nabu Casa) is configured (`.cloud/` holds its certs/auth — never read or expose these).
- **Blueprints** present: `motion_light.yaml`, `notify_leaving_zone.yaml` (automation), `confirmable_notification.yaml` (script) — all under `blueprints/*/homeassistant/`.
