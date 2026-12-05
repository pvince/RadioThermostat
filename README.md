# Radio Thermostat CT80 — cloud protocol

Reverse engineering the **cloud protocol** of the Radio Thermostat CT80, so the Home Assistant
[`radiotherm`](https://github.com/home-assistant/core/tree/dev/homeassistant/components/radiotherm)
integration can receive pushed state instead of polling the thermostat.

The vendor cloud service (`ws.radiothermostat.com`) was shut down years ago, but the thermostat
still contains the client half of that protocol. That makes it recoverable from the device itself
and from firmware.

Three cloud capabilities are in scope, in priority order:

1. View current thermostat state
2. Set up schedules
3. View historic temperature / setpoint / heat-and-AC runtime data

Re-implementing the local REST API is a **non-goal** — it is already documented and wrapped.

## Status

| Area | State |
|---|---|
| Local REST API | Documented as an OpenAPI 3.1 spec, 62 operations, lint-clean |
| Cloud protocol | Crypto, framing and payloads recovered from firmware and live captures; documented as a reference skill |
| Home Assistant integration | Not started — depends on the two above |

## Two APIs — do not confuse them

| | Local REST API | Cloud protocol |
|---|---|---|
| Direction | Client polls `http://<thermostat>/tstat` | Thermostat POSTs to a server every ~300 s |
| Transport | Plain JSON over HTTP | JSON header + AES-128-CBC ciphertext |
| Auth | None | `uuid` + `authkey` derived keys |
| Docs | [API PDF](docs/RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf) | [skill](.github/skills/radiotherm-cloud-protocol/SKILL.md) |

The local API is the *control surface* — how you actually change a setpoint. The cloud protocol is
the *transport* being reverse-engineered. Most work touches both.

## Repository layout

```
docs/
  openapi/                     OpenAPI 3.1 spec of the local REST API
    radiotherm.yaml            entry point — open this one
    paths/                     operations, grouped by subsystem
    schemas/                   request/response bodies and shared primitives
    dist/                      generated bundle (committed) and HTML (gitignored)
  RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf
  operating_manual/            CT-80 user manuals
  superpowers/                 design notes and implementation plans
  radiotherm                   pointer to the Python wrapper
.github/skills/
  radiotherm-cloud-protocol/   the cloud protocol reference
AGENTS.md                      project guidelines and working style
NOTES.md                       local notes, including how to run the sniffer
```

## The OpenAPI specification

[`docs/openapi/radiotherm.yaml`](docs/openapi/radiotherm.yaml) describes the local HTTP API
transcribed from the vendor PDF and cross-checked against the `radiotherm` wrapper. It is
auditable: every schema and operation carries `x-pdf-section` pinning it to the table it came from,
and anything not taken from the PDF is marked with `x-source` / `x-verification`.

Requires Node 20.19 or later. Run from the repository root:

```bash
npm install
```

| Command | Does |
|---|---|
| `npm run lint` | Validates the spec. Zero errors is the acceptance bar. |
| `npm run bundle` | Regenerates `docs/openapi/dist/radiotherm.bundled.yaml`. Run after any change. |
| `npm run preview` | Writes a rendered `docs/openapi/dist/radiotherm.html`. Static file, not a server. |

The bundled YAML is committed because it is the reviewable artifact; the HTML is a build output and
is gitignored. See [`docs/openapi/README.md`](docs/openapi/README.md) for the spec's own conventions
and the reasoning behind the disabled lint rules.

## The cloud protocol

[`.github/skills/radiotherm-cloud-protocol/SKILL.md`](.github/skills/radiotherm-cloud-protocol/SKILL.md)
documents the encrypted push channel: message framing, AES/HMAC key derivation, the
`main_header`/`tstat`/`diagnostics` payload, `cloud_request` commands, and the eventlog and datalog
history endpoints.

The crypto and message shapes come from
[ceesb/radiothermostat_cloud](https://github.com/ceesb/radiothermostat_cloud) — a fork of which
reverse engineered a CT-50 V1.94 firmware image and captured live traffic. The CT80 shares the
protocol. Treat every claim there as *observed*, not *specified*; the vendor never published it.

To capture your own traffic, point the thermostat at a local server and run the sniffer in
non-forward mode. [`NOTES.md`](NOTES.md) has the exact commands, including how to restore the
device's cloud URL afterwards.

## Device constraints

These come from the hardware and shape every design decision:

- **The web server is single-threaded.** One slow request blocks everything.
- **No chunked transfer encoding.** Always send `Content-Length`.
- **The device is slow and times out while actively heating or cooling.** Keep request frequency low.
- **Temperatures are Fahrenheit floats with 0.5° resolution.** Round with `round(t * 2) / 2`.
- **`-1` is a sentinel for "invalid / busy".** Any field returning `-1` means the read failed —
  raise, do not coerce.
- **`POST /tstat` with `t_heat`/`t_cool` implicitly switches `tmode`.** Use `it_heat`/`it_cool` when
  the mode must not change.
- **Setting the device time clears `hold`.** A firmware quirk, not a bug in our code.

## Reference material

- [RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf](docs/RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf) — the local REST API spec. Authoritative for `/tstat`, `/tstat/program`, `/sys`, `/cloud`.
- [mhrivnak/radiotherm](https://github.com/mhrivnak/radiotherm) — the Python wrapper used by Home Assistant.
- [ceesb/radiothermostat_cloud](https://github.com/ceesb/radiothermostat_cloud) — prior art: crypto, sniffer, and observed message captures.
- [home-assistant/core `radiotherm`](https://github.com/home-assistant/core/tree/dev/homeassistant/components/radiotherm) — the integration to eventually update.

## Working style

Reverse engineering claims must be **evidence-backed**. Cite the PDF page, the captured message, or
the firmware offset — never state a protocol detail as fact because it "seems likely". When a
capture and the PDF disagree, the capture wins: the PDF describes the local API, not the cloud
protocol. Prefer capturing real traffic over guessing.

See [`AGENTS.md`](AGENTS.md) for the full guidelines.
