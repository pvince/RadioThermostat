# Radio Thermostat OpenAPI specification

An OpenAPI 3.1.0 description of the thermostat's local REST API, transcribed from
[RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf](../RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf)
and cross-checked against the [radiotherm](https://github.com/mhrivnak/radiotherm) wrapper.

This describes the **local** API — plain HTTP with no authentication. It does not describe the
encrypted cloud push protocol. See
[`.github/skills/radiotherm-cloud-protocol/SKILL.md`](../../.github/skills/radiotherm-cloud-protocol/SKILL.md)
for that.

## Layout

- `radiotherm.yaml` — the entry point. Open this one.
- `paths/` — operation objects, grouped by subsystem (`tstat`, `program`, `sys`, `cloud`).
- `schemas/` — request and response bodies, plus the shared `primitives.yaml` and `responses.yaml`.
- `dist/radiotherm.bundled.yaml` — generated single file. Do not edit by hand.

## Commands

Run from the repository root, after `npm install`.

| Command | Does |
|---|---|
| `npm run lint` | Validates the spec. Zero errors is the acceptance bar. |
| `npm run bundle` | Regenerates `dist/radiotherm.bundled.yaml`. Run after any change. |
| `npm run preview` | Writes a rendered `dist/radiotherm.html`. Static file — no server, no live reload. |

`lint` and `bundle` are the two that matter; `preview` is for reading the docs by hand.

## Conventions

- **Units and the `-1` sentinel live only in `schemas/primitives.yaml`.** Change them there.
- **`paths/*.yaml` never contain an inline `schema` holding a `type:`.** They `$ref` into `schemas/`.
- **`x-` extensions always have a matching `description`.** A renderer that ignores extensions must
  still tell the reader the same thing.
- **Provenance is recorded.** `x-source` and `x-verification` mark anything not taken from the PDF:
  `radiotherm-wrapper` for the paths only the Python wrapper attests, and
  `radiothermostat-cloud-capture` for the `/cloud` fields, which come from a captured CT-50 rather
  than the PDF.
- **Deprecated operations carry `deprecated: true`.** Five are marked: `/sys/info`, `/cloud/url`
  (GET and POST) and `/cloud/authkey` (GET and POST).

## Why some lint rules are disabled

See the comments in [`redocly.yaml`](../../redocly.yaml). The short version: the device's URI space
is `snake_case` and singular, and the vendor PDF carries no licence to declare and no JSON 4xx
contract beyond a bare 404.
