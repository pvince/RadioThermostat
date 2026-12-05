# Project Guidelines

## What this project is

Reverse-engineer the **cloud protocol** of the Radio Thermostat CT80 so the Home Assistant
`radiotherm` integration can receive pushed state instead of polling the thermostat.

The vendor cloud service (`ws.radiothermostat.com`) was shut down years ago. The thermostat
still contains the client half of that protocol, so the protocol is recoverable from the device
and from firmware.

Three cloud capabilities are in scope, in priority order:

1. View current thermostat state
2. Set up schedules
3. View historic temperature / setpoint / heat-and-AC runtime data

**Non-goal:** re-implementing the local REST API. That is already documented and wrapped.

## Two APIs — do not confuse them

| | Local REST API | Cloud protocol |
|---|---|---|
| Direction | Client polls `http://<thermostat>/tstat` | Thermostat POSTs to a server every ~300 s |
| Transport | Plain JSON over HTTP | JSON header + AES-128-CBC ciphertext |
| Auth | None | `uuid` + `authkey` derived keys |
| Docs | [API PDF](docs/RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf) | [skill](.github/skills/radiotherm-cloud-protocol/SKILL.md) |

The local API is the *control surface* (how you actually change a setpoint). The cloud protocol is
the *transport* being reverse-engineered. Most work touches both.

## Reference material

- [RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf](docs/RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf) — the local REST API spec. Authoritative for `/tstat`, `/tstat/program`, `/sys`, `/cloud`.
- [docs/radiotherm](docs/radiotherm) — pointer to [mhrivnak/radiotherm](https://github.com/mhrivnak/radiotherm), the Python wrapper used by Home Assistant.
- [ceesb/radiothermostat_cloud](https://github.com/ceesb/radiothermostat_cloud) — prior art: crypto, sniffer, and observed message captures. **Read this before designing anything.**
- [home-assistant/core `radiotherm`](https://github.com/home-assistant/core/tree/dev/homeassistant/components/radiotherm) — the integration to eventually update.

## Hard constraints that shape every design

These come from the device and are not negotiable:

- **The thermostat's web server is single-threaded.** Connections are processed serially. One slow request blocks everything.
- **No chunked transfer encoding.** Send `Content-Length`.
- **The device is slow and times out while actively heating or cooling.** Home Assistant's existing integration keeps calls to a bare minimum for this reason.
- **Temperatures are Fahrenheit floats with 0.5° resolution.** Round with `round(t * 2) / 2`.
- **`-1` is a sentinel for "invalid / busy".** Any field returning `-1` means the read failed — raise, do not coerce.
- **`POST /tstat` with `t_heat`/`t_cool` implicitly switches `tmode`.** Use `it_heat`/`it_cool` when you must not change the mode.
- **Setting the device time clears `hold`.** This is a firmware quirk, not a bug in our code.

## Conventions

- Python 3, standard library first. The existing wrapper deliberately has no runtime dependencies beyond `urllib`.
- **Thin wrapper, no caching.** `radiotherm` exists partly because the older `Python-TStat` cached results implicitly. Do not add hidden state.
- Unit tests with `unittest`, no network. Mock at the `urlopen` boundary. See the upstream `tests/` layout for the pattern.
- Keep protocol constants (endpoints, field names, command keys) in one module rather than scattered string literals.

## Build and test

There is no application code and no test suite. The OpenAPI specification in `docs/openapi/` is
validated by Redocly CLI, pinned in `package.json`. Run from the repository root after `npm install`:

| Command | Does |
|---|---|
| `npm run lint` | Validates `docs/openapi/radiotherm.yaml`. Must report zero errors. |
| `npm run bundle` | Regenerates `docs/openapi/dist/radiotherm.bundled.yaml`. |
| `npm run preview` | Writes a rendered `docs/openapi/dist/radiotherm.html`. Static file, not a server. |

The bundled output is committed, so it must be regenerated whenever the spec changes. See
[docs/openapi/README.md](docs/openapi/README.md) for the specification's own conventions.

## Working style

- Reverse engineering claims must be **evidence-backed**. Cite the PDF page, the captured message, or the firmware offset. Do not state a protocol detail as fact because it "seems likely".
- When a capture and the PDF disagree, the capture wins — the PDF describes the local API, not the cloud protocol.
- Prefer capturing real traffic over guessing. The sniffer in the prior-art repo can run in non-forward mode against a local server.
