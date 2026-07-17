# Home Assistant Config

Configuration directory for a Home Assistant OS instance (Raspberry Pi 4).

This is a brand-new build-out after a multi-year break from Home Assistant. A previous, much more extensive setup exists at [jonesy-cat/homeassistant-config](https://github.com/jonesy-cat/homeassistant-config) — kept as reference for features worth rebuilding here, not as code to copy forward as-is. New config in this repo should follow current best practices rather than mirror old patterns.

## Layout

- `configuration.yaml` — core config (minimal; most setup is done via the UI)
- `automations.yaml`, `scripts.yaml`, `scenes.yaml` — YAML-defined automations/scripts/scenes (most are managed via the UI and live in `.storage/`, which isn't tracked in git)
- `blueprints/` — reusable automation and script blueprints
- `custom_components/` — third-party integrations installed via HACS or manually

## Notes

- `.storage/`, `secrets.yaml`, `.cloud/`, and the `*.db` files are gitignored since they contain live state and secrets.
- See `CLAUDE.md` for more detailed notes if you're using Claude Code on this repo.
