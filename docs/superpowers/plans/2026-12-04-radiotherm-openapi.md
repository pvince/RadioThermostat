# Radio Thermostat OpenAPI Specification Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce an OpenAPI 3.1.0 description of the Radio Thermostat local REST API at `docs/openapi/radiotherm.yaml`, covering all 39 paths, that lints clean and bundles to a single file.

**Architecture:** Split YAML. A root `radiotherm.yaml` holds `info`/`servers`/`tags`/`security` and one `$ref` per path into `paths/*.yaml`. Path files hold operation objects only and `$ref` their request and response bodies into `schemas/*.yaml`. Schemas `$ref` `primitives.yaml` for units. The dependency graph is strictly one-way, so `redocly bundle` is trivially correct.

**Tech Stack:** OpenAPI 3.1.0, YAML, Redocly CLI 2.87.0 via npm, Node 22.

**Design document:** [2026-12-04-radiotherm-openapi-design.md](../specs/2026-12-04-radiotherm-openapi-design.md)

---

## Preconditions

The workspace is **not** a git repository (`git rev-parse` fails). Task 1 initialises one. If you
prefer to use an existing repository checkout, skip the `git init` step and keep the commits.

**PowerShell users:** never write JSON or YAML with `Set-Content -Encoding utf8`. PowerShell 5.1
emits a UTF-8 BOM and Volta refuses to parse the resulting `package.json` with
`Could not parse project manifest`. Agents using the `create`/`edit` tools are unaffected — those
write BOM-free UTF-8. If you write `package.json` from a shell, use:

```powershell
[IO.File]::WriteAllText(
  (Join-Path $PWD "package.json"),
  $content,
  (New-Object System.Text.UTF8Encoding($false))
)
```

---

## File structure

| File | Responsibility |
|---|---|
| `package.json` | npm scripts; pins `@redocly/cli` |
| `redocly.yaml` | lint config; documents every disabled rule |
| `docs/openapi/radiotherm.yaml` | root document: `openapi`, `info`, `servers`, `tags`, `security`, `paths` |
| `docs/openapi/paths/tstat.yaml` | 24 `/tstat*` operation objects |
| `docs/openapi/paths/program.yaml` | 2 `/tstat/program/*` operation objects |
| `docs/openapi/paths/sys.yaml` | 7 `/sys*` operation objects |
| `docs/openapi/paths/cloud.yaml` | 3 `/cloud*` operation objects |
| `docs/openapi/schemas/primitives.yaml` | `Temperature`, `TimeOfDay`, `ModeName`, `DayName`, `Tmode`, `Fmode`, `EnabledFlag`, `ProgramMode`, `HttpdHandlers` |
| `docs/openapi/schemas/responses.yaml` | `Success`, `ErrorResponse`, `InvalidApiResponse`, `NotFound` |
| `docs/openapi/schemas/tstat.yaml` | `TstatState`, `TstatUpdate`, and the 22 single-purpose thermostat schemas |
| `docs/openapi/schemas/program.yaml` | `DaySchedule`, `DayProgram`, `WeekProgram` |
| `docs/openapi/schemas/hvac.yaml` | `HvacSettingsCt30`, `HvacSettingsCt80`, `HvacSettings` |
| `docs/openapi/schemas/sys.yaml` | `SystemInfo`, `Services`, `SystemName`, `SystemCommandUpdate`, `SystemMode`, `NetworkConfig`, `SystemInfoDeprecated` |
| `docs/openapi/schemas/cloud.yaml` | `CloudConfigState`, `CloudConfigUpdate`, `CloudUrl`, `CloudAuthkey` |
| `docs/openapi/README.md` | the three commands and what each does |
| `docs/openapi/dist/radiotherm.bundled.yaml` | generated single-file artifact (committed) |

**Boundary rules enforced by review, not by tooling:**

- `paths/*.yaml` contain no inline `schema:` holding a `type:`. Every body is a `$ref`.
- `schemas/*.yaml` never reference `../paths/`.
- Units (`°F`, `0.5` resolution, `x-sentinel`) are declared once, in `primitives.yaml`.

---

## Path-count checkpoints

The spec must end with **39 paths**: 36 described by the PDF plus 3 attested only by the wrapper.
Use these checkpoints to catch a dropped resource early.

| After task | Paths | Added |
|---|---|---|
| 4 | 1 | `/tstat` |
| 5 | 7 | +6 identity/display |
| 6 | 14 | +7 Rev-B settings part 1 |
| 7 | 23 | +9 timing/humidity/baffle |
| 8 | 24 | +`/tstat/hvac_settings` |
| 9 | 26 | +2 program |
| 10 | 29 | +3 wrapper-attested |
| 11 | 36 | +7 system |
| 12 | 39 | +3 cloud |

---

## Table → schema mapping

The PDF contains 32 numbered tables. Thirty-one carry data representations; Table 32 is the
cross-model feature matrix, which becomes `x-device-models` extensions rather than a schema. Task 14
audits that all 31 are present.

| Table | Schema(s) | Task |
|---|---|---|
| 1 Thermostat API Version | `ApiVersion` | 5 |
| 2 Thermostat Resource | `TstatState`, `TstatUpdate` | 4 |
| 3 Program for a day | `DaySchedule`, `DayProgram`, `WeekProgram` | 9 |
| 4 Thermostat Model | `ThermostatModel` | 5 |
| 5 Thermostat LED | `LedUpdate` | 5 |
| 6 UMA | `UmaUpdate` | 5 |
| 7 PMA | `PmaUpdate` | 5 |
| 8 Remote Temperature | `RemoteTempState`, `RemoteTempUpdate` | 5 |
| 9 Lock Mode | `ThermostatLock` | 6 |
| 10 Simple Mode | `SimpleMode` | 6 |
| 11 Save Energy | `SaveEnergy` | 6 |
| 12 Temperature Swing | `TempSwing` | 6 |
| 13 Night Light | `NightLight` | 6 |
| 14 Temperature Differential | `TempDifferential` | 6 |
| 15 Stage Delay | `StageDelay` | 7 |
| 16 Fan Circulation Time | `FanCirculationTime` | 7 |
| 17 Humidity | `HumidityState` | 7 |
| 18 Humidifier Setpoint | `HumidifierSetpoint` | 7 |
| 19 Humidifier | `Humidifier` | 7 |
| 20 Dehumidifier | `Dehumidifier` | 7 |
| 21 External Dehumidifier | `ExtDehumidifier` | 7 |
| 22 Time Format | `TimeFormat` | 7 |
| 23 Air Baffle | `AirBaffleState` / `AirBaffleUpdate` | 7 |
| 24 HVAC Settings (3m50) | `HvacSettingsCt30` | 8 |
| 25 HVAC Settings (CT80) | `HvacSettingsCt80` | 8 |
| 26 `/sys` | `SystemInfo` | 11 |
| 27 `/sys/services` | `Services` | 11 |
| 28 `/sys/name` | `SystemName` | 11 |
| 29 `/sys/command` | `SystemCommandUpdate` | 11 |
| 30 `/sys/mode` | `SystemMode` | 11 |
| 31 `/sys/network` | `NetworkConfig` | 11 |
| 32 Differences between Thermostats | *(feature matrix → `x-device-models`)* | 5–8, 11 |

---

## Task 1: Scaffold npm, Redocly config, and git

**Files:**
- Create: `package.json`
- Create: `redocly.yaml`
- Create: `docs/openapi/dist/.gitkeep`

- [x] **Step 1: Verify Node and npm are available**

Run: `node --version; npm --version`
Expected: Node `v22.x` or newer, npm `10.x` or newer.

If `node --version` errors with `Could not parse project manifest`, a BOM-polluted `package.json`
already exists — delete it and redo Step 2 with the `[IO.File]::WriteAllText` form.

- [x] **Step 2: Create `package.json`**

```json
{
  "name": "radiotherm-openapi",
  "version": "0.0.0",
  "private": true,
  "description": "OpenAPI 3.1 description of the Radio Thermostat CT50/CT80 local REST API",
  "scripts": {
    "lint": "redocly lint docs/openapi/radiotherm.yaml",
    "bundle": "redocly bundle docs/openapi/radiotherm.yaml -o docs/openapi/dist/radiotherm.bundled.yaml",
    "preview": "redocly build-docs docs/openapi/radiotherm.yaml -o docs/openapi/dist/radiotherm.html"
  },
  "devDependencies": {
    "@redocly/cli": "^2.87.0"
  },
  "engines": {
    "node": ">=20.19.0",
    "npm": ">=10.0.0"
  }
}
```

`preview` uses `build-docs`, not `preview-docs` — the latter was removed in Redocly CLI 2.x.

- [x] **Step 3: Create `redocly.yaml`**

```yaml
extends:
  - recommended

rules:
  # The device's own URI space is snake_case and singular. Both rules produce errors
  # under `recommended` and must be switched off, or /tstat/air_baffle,
  # /tstat/save_energy and /tstat themselves would be rejected.
  paths-kebab-case: "off"
  path-segment-plural: "off"

  # Tag order carries meaning here: Thermostat -> System -> Cloud.
  tags-alphabetical: "off"

  # This document describes a vendor PDF that carries restrictive terms of use.
  # Declaring a licence for the API itself would misrepresent it.
  info-license: "off"

  # Pinned explicitly so a future change to `extends` cannot silently weaken them.
  struct: error
  no-unresolved-refs: error
  operation-operationId: error
  operation-operationId-unique: error
```

Note: `operation-4xx-response` is **left enabled**. Its pattern is `^4[0-9Xx]{2}$`, so an operation
that documents a `404` satisfies it. Every operation in this spec documents a `404`, so the rule
passes and still catches any operation where the 404 was forgotten.

- [x] **Step 4: Install Redocly CLI**

Run: `npm install --no-audit --no-fund`
Expected: `added N packages`.

Run: `npx redocly --version`
Expected: `2.87.0` or newer.

- [x] **Step 5: Create the dist placeholder**

```powershell
New-Item -ItemType Directory -Force -Path "docs/openapi/dist" | Out-Null
[IO.File]::WriteAllText(
  (Join-Path $PWD "docs/openapi/dist/.gitkeep"),
  "",
  (New-Object System.Text.UTF8Encoding($false))
)
```

- [x] **Step 6: Initialise git, if not already a repository**

Run: `git rev-parse --show-toplevel`
If it prints `fatal: not a git repository`, run `git init`.

- [x] **Step 7: Commit**

```bash
git add package.json package-lock.json redocly.yaml docs/openapi/dist/.gitkeep
git commit -m "build: add Redocly CLI scaffold for the OpenAPI spec"
```

---

## Task 2: Shared responses and primitives

**Files:**
- Create: `docs/openapi/schemas/responses.yaml`
- Create: `docs/openapi/schemas/primitives.yaml`

No lint in this task — the root document does not exist until Task 3, so Redocly has no entry
point. That is expected.

- [x] **Step 1: Create `schemas/responses.yaml`**

```yaml
Success:
  type: object
  description: |
    Returned by every successful POST.

    Firmware **prior to 1.04** returns the bare string `"Tstat Command Processed"` on success instead
    of this object.

    Firmware **1.04.64 and earlier** reports `{"success": 0}` even when the request contained invalid
    fields, and reports success when only some of several fields were valid.

    Firmware **1.04.82 and later** may report the count of fields actually processed, so `success`
    is not guaranteed to be 0. PDF section 2.7.2 states that a future release will return
    `{"success": n}` where n is the number of valid fields processed.
  properties:
    success:
      type: integer
      minimum: 0
      description: |
        Always 0 on current firmware. Future firmware reports the number of valid fields processed,
        so do not treat this as a fixed sentinel ? only as "the request succeeded".
      examples:
        - 0
  required:
    - success

PostResult:
  description: |
    The result of any POST: either `{"success": n}` or `{"error": -1}`.

    PDF section 2.7.2 states that **all** operations return these common success/error messages, so
    every POST in this API uses this union. The device does not signal a rejected POST with an HTTP
    status ? a client must inspect the body.
  oneOf:
    - $ref: "#/Success"
    - $ref: "#/ErrorResponse"

ErrorResponse:
  type: object
  description: |
    Returned when the POST body is missing a required field or is otherwise unusable. The most
    likely cause is an absent field in the request body.

    PDF section 1.2 warns that error codes are likely to be added and refined, so treat the value as
    an opaque negative code rather than testing for exactly -1.
  properties:
    error:
      type: integer
      description: Negative error code. -1 is the only one documented so far.
      examples:
        - -1
  required:
    - error

InvalidApiResponse:
  type: object
  description: |
    Returned for an unrecognised URI.

    PDF section 2.7.1 separately states that an invalid URI returns a 404 HTML page rather than this
    JSON body. Both behaviours are documented, so the `NotFound` response below declares both media
    types.
  properties:
    error_msg:
      type: string
      description: Human-readable message. Currently always `Invalid HTTP API`.
      examples:
        - Invalid HTTP API
  required:
    - error_msg

NotFound:
  description: |
    The URI is not implemented by this device.

    The PDF documents two different failure shapes for an unknown URI: a 404 HTML page redirecting
    back to the device home page (section 2.7.1) and `{"error_msg": "Invalid HTTP API"}`
    (section 2.7.2). Both are declared, because a client must handle whichever it receives.

    Which resources exist varies by model. Use `GET /sys/services` to discover the real set.
  content:
    application/json:
      schema:
        $ref: "#/InvalidApiResponse"
      examples:
        json:
          summary: JSON error body
          value:
            error_msg: Invalid HTTP API
    text/html:
      schema:
        type: string
        description: An HTML page redirecting to the device's home page.
      examples:
        html:
          summary: HTML redirect page
          value: '<html><head><meta http-equiv="refresh" content="0;url=/"></head></html>'
```

- [x] **Step 2: Create `schemas/primitives.yaml`**

```yaml
Temperature:
  type: number
  multipleOf: 0.5
  description: |
    A temperature in degrees Fahrenheit, quantised to 0.5 °F.

    A value of `-1` means the thermostat failed to read the sensor. It is a transient error, not a
    temperature. Clients must treat `-1` as a failure and must not clamp, coerce or round it into a
    plausible value.
  x-sentinel: -1

TimeOfDay:
  type: object
  description: |
    The thermostat's internal clock.

    The PDF's prose names these fields `hours` and `minutes`; every worked example in the PDF and
    every captured cloud payload uses `hour` and `minute`. The examples and captures are
    authoritative.
  properties:
    day:
      type: integer
      minimum: 0
      maximum: 6
      description: Day of week, 0 = Monday through 6 = Sunday.
    hour:
      type: integer
      minimum: 0
      maximum: 23
      description: Hours elapsed since midnight.
    minute:
      type: integer
      minimum: 0
      maximum: 59
      description: Minutes elapsed since the start of the hour.
  required:
    - day
    - hour
    - minute

ModeName:
  type: string
  enum:
    - heat
    - cool
  description: Program family. Only `heat` and `cool` exist.

DayName:
  type: string
  enum:
    - mon
    - tue
    - wed
    - thu
    - fri
    - sat
    - sun
  description: Three-letter day abbreviation, as used in the URI.

Tmode:
  type: integer
  enum:
    - 0
    - 1
    - 2
    - 3
  description: |
    Operating mode: 0 = OFF, 1 = HEAT, 2 = COOL, 3 = AUTO.

    Value 3 (AUTO) is unavailable on CT-30-based hardware.
  x-sentinel: -1

Fmode:
  type: integer
  enum:
    - 0
    - 1
    - 2
  description: |
    Fan mode: 0 = AUTO, 1 = AUTO/CIRCULATE, 2 = ON.

    Value 1 (AUTO/CIRCULATE) is unavailable on CT-30-based hardware.
  x-sentinel: -1

EnabledFlag:
  type: integer
  enum:
    - 0
    - 1
  description: 0 = disabled, 1 = enabled.
  x-sentinel: -1

HttpdHandlers:
  type: object
  description: |
    Map of URI to a two-element array of `[get_allowed, post_allowed]`.

    Keys are URIs and vary by model and firmware, so they are not enumerated. Example:
    `{"/tstat": [1, 1], "/sys/services": [1, 0]}`.
  additionalProperties:
    type: array
    description: |
      Exactly two integers. The tuple is closed by `items: false`, which forbids a third element ?
      `prefixItems` alone would allow one.
    minItems: 2
    prefixItems:
      - type: integer
        enum:
          - 0
          - 1
        description: 1 if GET is allowed.
      - type: integer
        enum:
          - 0
          - 1
        description: 1 if POST is allowed.
    items: false
```

- [x] **Step 3: Commit**

```bash
git add docs/openapi/schemas/responses.yaml docs/openapi/schemas/primitives.yaml
git commit -m "feat(spec): add shared responses and primitive types"
```

---

## Task 3: Root document, and first clean lint

**Files:**
- Create: `docs/openapi/radiotherm.yaml`

- [x] **Step 1: Create `docs/openapi/radiotherm.yaml`**

The `info.description` is load-bearing: it is where a rendered doc or an AI reader learns the
device's behavioural contract. Do not shorten it.

```yaml
openapi: 3.1.0

info:
  title: Radio Thermostat Local API
  version: "1.3"
  description: |
    # Radio Thermostat Local API

    An OpenAPI description of the local HTTP API documented in *Radio Thermostat Company of
    America Wi-Fi USNAP Module API, Version 1.3, 22 March 2012*. That document describes
    **Thermostat API version 100** and **System API version 113**.

    This is the API the thermostat serves on the local network. It is **not** the cloud push
    protocol, in which the thermostat POSTs AES-encrypted state to a remote server.

    ## This API is unauthenticated

    Any host on the local network can read every value and change every setting. There is no
    authentication, no authorisation and no TLS. A `GET /cloud` reveals the cloud `authkey`, which
    is the sole secret from which the cloud protocol's encryption keys derive.

    ## The `-1` sentinel

    Any thermostat-specific value may report `-1` to indicate that the device failed to read it.
    This is transient and is not a valid value for any field. See PDF section 2.7.3.

    Clients must detect `-1` and raise. Do not clamp, coerce or round it.

    ## Forward compatibility

    The PDF (section 1.2) requires clients to tolerate change:

    - Field ordering within a JSON object is not significant.
    - Unknown fields in a response must be ignored, not rejected.
    - Arrays may gain additional columns. Locate columns by header name, never by position.
    - New error codes may appear. A client must handle codes it does not recognise.

    ## Device constraints that shape every client

    - **The web server is single-threaded.** Connections are processed serially. One slow request
      blocks every other request until it completes.
    - **Chunked transfer encoding is not supported.** Always send `Content-Length`.
    - **The device is slow, and times out while actively heating or cooling.** Keep request
      frequency low.
    - **Setting the device time clears `hold`.** This is a firmware quirk.

    ## `t_heat`, `t_cool` and mode switching

    Per PDF section 2.6.3, POSTing `t_heat` switches the thermostat to HEAT and POSTing `t_cool`
    switches it to COOL. Each property that carries this behaviour records it in an
    `x-implies-tmode` extension.

    To change a setpoint **without** changing the operating mode, use `it_heat` or `it_cool`
    instead. They carry no `x-implies-tmode`.

    ## No server-error contract

    The source document describes no 5xx behaviour, so none is declared here. Treat an unexpected
    status as an unmodelled failure rather than assuming a specific error shape.

    ## Coverage

    36 paths are transcribed from the PDF. Three further paths — `/tstat/ttemp`, `/tstat/datalog`
    and `/tstat/power` — are attested only by the `radiotherm` Python wrapper and are marked
    `x-source: radiotherm-wrapper` with `x-verification: unconfirmed`.

  contact:
    name: Project repository
    url: https://github.com/mhrivnak/radiotherm

servers:
  - url: "http://{host}"
    description: The thermostat on the local network. No TLS is offered by the device.
    variables:
      host:
        default: 192.168.1.101
        description: IP address or hostname of the thermostat.

tags:
  - name: Thermostat
    description: |
      The `tstat` subsystem. Reading current state, and controlling setpoints, modes, schedules,
      humidity and the hardware configuration of the unit itself.
  - name: System
    description: |
      The `sys` subsystem. Device identity, WiFi configuration, system name, and the reboot
      command.
  - name: Cloud
    description: |
      The `cloud` subsystem. Read and change where the thermostat pushes its state. This is how a
      device that no longer has a vendor cloud is redirected to a local server.

security: []

paths: {}
```

- [x] **Step 2: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉` and exit code 0.

A `No paths defined` message is acceptable at this point — `paths: {}` is replaced in Task 4. Any
other error means the root document is malformed.

- [x] **Step 3: Verify the exit code explicitly**

Run: `npm run lint; echo "exit=$?"`
Expected: `exit=0`

- [x] **Step 4: Commit**

```bash
git add docs/openapi/radiotherm.yaml
git commit -m "feat(spec): add root document with info, servers, tags and scope notes"
```

---

## Task 4: The `/tstat` composite — state and update

**Files:**
- Create: `docs/openapi/schemas/tstat.yaml`
- Create: `docs/openapi/paths/tstat.yaml`
- Modify: `docs/openapi/schemas/primitives.yaml` (append `ProgramMode`)
- Modify: `docs/openapi/radiotherm.yaml` (the `paths:` block)

This is the most important resource in the document. `TstatState` and `TstatUpdate` are the two
schemas every client depends on.

- [x] **Step 1: Add `ProgramMode` to `schemas/primitives.yaml`**

Append to `primitives.yaml`:

```yaml
ProgramMode:
  type: integer
  enum:
    - 0
    - 1
    - 2
    - 3
  description: |
    Active program: 0 = Program A, 1 = Program B, 2 = Vacation, 3 = Holiday.

    Not available on CT-30-based hardware, and not on CT80 Revision A.
  x-sentinel: -1
```

- [x] **Step 2: Create `schemas/tstat.yaml`**

```yaml
TstatState:
  type: object
  description: |
    Current state of the thermostat, as returned by `GET /tstat`. PDF Table 2.

    No field is required. The PDF's own error example is
    `{"tmode": -1, "fmode": 2, "temp": -1, "hold": 1}`, so a field may be absent or may be `-1`.
  properties:
    temp:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Current room temperature.
    tmode:
      allOf:
        - $ref: "./primitives.yaml#/Tmode"
      description: |
        Current operating mode: 0 = OFF, 1 = HEAT, 2 = COOL, 3 = AUTO.
    fmode:
      allOf:
        - $ref: "./primitives.yaml#/Fmode"
      description: |
        Current fan mode: 0 = AUTO, 1 = AUTO/CIRCULATE, 2 = ON.
    override:
      type: integer
      description: |
        1 when a temporary target override is active, 0 otherwise.

        Firmware prior to 1.04 may report **any non-zero value** while an override is active, so
        test for non-zero rather than equality with 1.

        On CT-30-based hardware this reads 0 even when an override is active. That is a firmware
        defect described in PDF Table 32, not a client error.
      x-sentinel: -1
    hold:
      allOf:
        - $ref: "./primitives.yaml#/EnabledFlag"
      description: |
        1 when hold is enabled, 0 when disabled. Setting the device time clears this.
    t_heat:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: |
        Target heat setpoint.

        Some firmware flavours store the absolute target rather than the temporary target when this
        is POSTed. `t_type_post` reports which. That behaviour is deprecated.
    t_cool:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: |
        Target cool setpoint.

        Some firmware flavours store the absolute target rather than the temporary target when this
        is POSTed. `t_type_post` reports which. That behaviour is deprecated.
    it_heat:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Temporary target heat setpoint that does not change the operating mode.
    it_cool:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Temporary target cool setpoint that does not change the operating mode.
    a_heat:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Absolute target heat setpoint.
    a_cool:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Absolute target cool setpoint.
    a_mode:
      type: integer
      enum:
        - 0
        - 1
      description: |
        0 disables absolute target temperature mode, 1 enables it.

        Read-only. PDF Table 2 marks this GET-only; it cannot be set through `POST /tstat`.
    t_type_post:
      type: integer
      enum:
        - 0
        - 1
        - 2
      deprecated: true
      description: |
        0 = POSTing `t_heat`/`t_cool` sets the temporary target, 1 = it sets the absolute target,
        2 = unknown.

        Deprecated in PDF section 2.4 and will be removed. Do not build new logic on it.
    tstate:
      type: integer
      enum:
        - 0
        - 1
        - 2
      description: |
        HVAC operating state: 0 = OFF, 1 = HEAT, 2 = COOL. May be unavailable on some models.
      x-sentinel: -1
    fstate:
      type: integer
      enum:
        - 0
        - 1
      description: Fan operating state, 0 = OFF, 1 = ON. Only reported by CT-30-based units.
      x-sentinel: -1
    time:
      allOf:
        - $ref: "./primitives.yaml#/TimeOfDay"
      description: The thermostat's internal clock.
    program_mode:
      allOf:
        - $ref: "./primitives.yaml#/ProgramMode"
      description: |
        Active program: 0 = Program A, 1 = Program B, 2 = Vacation, 3 = Holiday.
    ttarget:
      type: integer
      enum:
        - 0
        - 1
        - 2
      description: |
        The target the thermostat is currently driving toward: 0 = Off, 1 = Heat, 2 = Cool. In AUTO
        mode this reports which of the two it picked.

        Unavailable on CT-30-based hardware and on CT80 Revision A.
      x-sentinel: -1
  x-pdf-section: "2.2.2 / Table 2"

TstatUpdate:
  type: object
  minProperties: 1
  description: |
    A partial update to the thermostat. PDF Table 2, POST column.

    Send any subset of these fields. `minProperties: 1` forbids an empty body; every other
    combination is accepted by the device, though only some are meaningful.

    Common bodies:

    - `{"tmode": 1, "t_heat": 72}` — switch to HEAT and set the target.
    - `{"hold": 1}` — enable hold without touching the setpoint.
    - `{"it_heat": 70}` — set the heat target on a non-HEAT unit without changing mode.
    - `{"time": {"day": 0, "hour": 14, "minute": 30}}` — set the clock; **this clears `hold`**.
  properties:
    tmode:
      allOf:
        - $ref: "./primitives.yaml#/Tmode"
      description: |
        Set the operating mode: 0 = OFF, 1 = HEAT, 2 = COOL, 3 = AUTO.
    fmode:
      allOf:
        - $ref: "./primitives.yaml#/Fmode"
      description: |
        Set the fan mode: 0 = AUTO, 1 = AUTO/CIRCULATE, 2 = ON.
    hold:
      allOf:
        - $ref: "./primitives.yaml#/EnabledFlag"
      description: 1 enables hold, 0 disables it.
    t_heat:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Set the heat target. **Switches the thermostat to HEAT.**
      x-implies-tmode: 1
    t_cool:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Set the cool target. **Switches the thermostat to COOL.**
      x-implies-tmode: 2
    it_heat:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Set the heat target without changing the operating mode.
    it_cool:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Set the cool target without changing the operating mode.
    a_heat:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Set the absolute heat target.
    a_cool:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Set the absolute cool target.
    time:
      allOf:
        - $ref: "./primitives.yaml#/TimeOfDay"
      description: |
        Set the thermostat's clock.

        **This clears `hold`.** That is firmware behaviour, not a client mistake. Re-send `hold`
        after setting the time if you need it to stay on.
    program_mode:
      allOf:
        - $ref: "./primitives.yaml#/ProgramMode"
      description: |
        Set the active program: 0 = Program A, 1 = Program B, 2 = Vacation, 3 = Holiday.
  x-pdf-section: "2.2.2 / Table 2"

ApiVersion:
  type: object
  description: The thermostat API version implemented by this device. PDF Table 1.
  properties:
    version:
      type: integer
      description: Integer version number. PDF version 1.3 describes version 100.
  required:
    - version
  x-pdf-section: "2.2.1 / Table 1"
```

- [x] **Step 3: Create `paths/tstat.yaml` with only `/tstat`**

```yaml
/tstat:
  get:
    operationId: getTstat
    summary: Get current thermostat state
    description: |
      Returns the current state of the thermostat: room temperature, modes, setpoints, HVAC state
      and clock. This is the resource a client polls.

      Individual fields may be absent or report `-1` if the device could not read them.
    tags:
      - Thermostat
    responses:
      "200":
        description: The current state. Fields are individually optional.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/TstatState"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
  post:
    operationId: updateTstat
    summary: Update thermostat state
    description: |
      Applies a partial update. Send any subset of the writable fields; at least one is required.

      **`t_heat` implies HEAT and `t_cool` implies COOL.** The device switches operating mode to
      match. Use `it_heat`/`it_cool` to set a setpoint without changing mode.

      **Setting `time` clears `hold`.**
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/TstatUpdate"
    responses:
      "200":
        description: |
          Update applied, **or rejected**.

          The PDF documents no HTTP status for a failed POST ? only the response *body* changes to
          `{"error": -1}` (section 2.7.2), and even that is described as future-firmware behaviour.
          The only status the PDF names anywhere is 404 for an unknown URI. So a client must inspect
          the body rather than the status code.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
```

- [x] **Step 4: Wire `/tstat` into the root document**

Replace `paths: {}` in `docs/openapi/radiotherm.yaml` with:

```yaml
paths:
  /tstat:
    $ref: "./paths/tstat.yaml#/~1tstat"
```

Note the pointer escaping: inside a `$ref` fragment, `/` in a path key becomes `~1`. Writing
`#/tstat` would look for a key named `tstat` and fail with `Can't resolve $ref`.

- [x] **Step 5: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

If you see `Can't resolve $ref` naming `#/tstat`, the `~1` escaping is wrong.

- [x] **Step 6: Verify the path count**

Run: `npm run bundle > $null 2>&1; (Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `1`

- [x] **Step 7: Commit**

```bash
git add docs/openapi/schemas/primitives.yaml docs/openapi/schemas/tstat.yaml docs/openapi/paths/tstat.yaml docs/openapi/radiotherm.yaml
git commit -m "feat(spec): add /tstat composite state and update schemas"
```

---
## Task 5: Identity and display resources

**Files:**
- Modify: `docs/openapi/schemas/tstat.yaml`
- Modify: `docs/openapi/paths/tstat.yaml`
- Modify: `docs/openapi/radiotherm.yaml`

Covers Tables 1, 4, 5, 6, 7, 8.

- [x] **Step 1: Append these schemas to `schemas/tstat.yaml`**

```yaml
ApiVersion:
  type: object
  description: The thermostat API version implemented by this device. PDF Table 1.
  properties:
    version:
      type: integer
      description: Integer version number. PDF version 1.3 describes version 100.
  required:
    - version
  x-pdf-section: "2.2.1 / Table 1"

ThermostatModel:
  type: object
  description: |
    Model number and thermostat firmware version. PDF Table 4.

    Distinct from the WiFi module's firmware, which `/sys` reports. Use both, plus `/tstat/version`
    and `/sys`'s `api_version`, to decide which features a unit supports.
  properties:
    model:
      type: string
      description: Model and firmware version.
      examples:
        - CT80 V2.14T
  required:
    - model
  x-pdf-section: "2.2.4 / Table 4"

LedUpdate:
  type: object
  description: |
    Controls the energy LED. PDF Table 5. POST only — the LED cannot be read through this API.

    The LED state is volatile: it changes when the device or WiFi module reboots, or when the
    thermostat itself updates it to show energy status.
  properties:
    energy_led:
      type: integer
      enum:
        - 0
        - 1
        - 2
        - 4
      description: 0 = Off, 1 = Green, 2 = Yellow, 4 = Red.
  required:
    - energy_led
  x-pdf-section: "2.2.5 / Table 5"

UmaUpdate:
  type: object
  minProperties: 1
  description: |
    Writes to the User Messaging Area. PDF Table 6. CT80 only.

    Writing a message turns the UMA on automatically, whatever `mode` says.
  properties:
    line:
      type: integer
      enum:
        - 0
        - 1
      description: Line number to write to.
    message:
      type: string
      description: Text to display.
    mode:
      type: integer
      enum:
        - 0
        - 2
      description: |
        0 = disabled, 2 = enabled.

        PDF Table 7 states this field controls both the UMA and the PMA, even though only Table 7
        lists it. Setting `message` turns the area on regardless of this value.
  x-pdf-section: "2.2.6 / Table 6"

PmaUpdate:
  type: object
  minProperties: 1
  description: |
    Writes to the Price Messaging Area. PDF Table 7.

    Writing a message turns the PMA on automatically, whatever `mode` says. The PMA can only
    display numbers.
  properties:
    line:
      type: integer
      enum:
        - 0
        - 1
        - 2
        - 3
      description: Line number to write to.
    message:
      type: string
      description: Numeric text to display.
    mode:
      type: integer
      enum:
        - 0
        - 2
      description: 0 = disabled, 2 = enabled.
  x-pdf-section: "2.2.6 / Table 7"

RemoteTempState:
  type: object
  description: |
    Current remote temperature configuration. PDF Table 8.

    When remote temperature mode is on, `rem_temp` replaces the local sensor reading as the
    thermostat's ambient temperature.
  properties:
    rem_mode:
      allOf:
        - $ref: "./primitives.yaml#/EnabledFlag"
      description: 1 when remote temperature mode is enabled.
  x-pdf-section: "2.2.7 / Table 8"

RemoteTempUpdate:
  type: object
  minProperties: 1
  description: |
    Sets the remote temperature, or disables remote temperature mode. PDF Table 8.

    POSTing `rem_temp` **automatically enables** remote temperature mode; `rem_mode` becomes 1
    without being asked. The only accepted value for `rem_mode` on POST is 0.
  properties:
    rem_mode:
      type: integer
      enum:
        - 0
      description: The only writable value. 0 disables remote temperature mode.
    rem_temp:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: |
        Remote temperature in degrees Fahrenheit. Replaces the local sensor reading. Sending this
        enables remote temperature mode.
  x-pdf-section: "2.2.7 / Table 8"
```

- [x] **Step 2: Append these operations to `paths/tstat.yaml`**

```yaml
/tstat/version:
  get:
    operationId: getTstatVersion
    summary: Get thermostat API version
    description: Integer thermostat API version. This specification describes version 100.
    tags:
      - Thermostat
    responses:
      "200":
        description: The thermostat API version.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/ApiVersion"

/tstat/model:
  get:
    operationId: getTstatModel
    summary: Get thermostat model and firmware version
    description: |
      Model number and thermostat firmware version, for example `{"model":"CT80 V2.14T"}`.

      The thermostat firmware version is distinct from the WiFi module firmware reported by `/sys`.
    tags:
      - Thermostat
    responses:
      "200":
        description: The model string.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/ThermostatModel"

/tstat/led:
  post:
    operationId: setTstatLed
    summary: Set the energy LED
    description: |
      Sets the colour of the energy LED. The LED state is volatile and may be overwritten by the
      thermostat itself.

      There is no GET; the LED cannot be read through this API.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/LedUpdate"
    responses:
      "200":
        description: LED updated.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/uma:
  post:
    operationId: setTstatUma
    summary: Write to the User Messaging Area
    description: |
      Displays a message on the User Messaging Area. CT80 only.

      Writing a message enables the UMA regardless of `mode`.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/UmaUpdate"
    responses:
      "200":
        description: Message written.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/pma:
  post:
    operationId: setTstatPma
    summary: Write to the Price Messaging Area
    description: |
      Displays numeric text on the Price Messaging Area.

      Writing a message enables the PMA regardless of `mode`. The PMA can only display numbers.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/PmaUpdate"
    responses:
      "200":
        description: Message written.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/remote_temp:
  get:
    operationId: getRemoteTemp
    summary: Get remote temperature configuration
    description: Reports whether remote temperature mode is enabled.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current remote temperature configuration.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/RemoteTempState"
  post:
    operationId: setRemoteTemp
    summary: Set remote temperature or disable remote temperature mode
    description: |
      POSTing `rem_temp` sets the remote temperature **and enables remote temperature mode**.
      POSTing `{"rem_mode": 0}` disables it.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/RemoteTempUpdate"
    responses:
      "200":
        description: Configuration updated.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
```

- [x] **Step 3: Wire the new paths into the root document**

Add to the `paths:` block in `radiotherm.yaml`, after the `/tstat` entry:

```yaml
  /tstat/version:
    $ref: "./paths/tstat.yaml#/~1tstat~1version"
  /tstat/model:
    $ref: "./paths/tstat.yaml#/~1tstat~1model"
  /tstat/led:
    $ref: "./paths/tstat.yaml#/~1tstat~1led"
  /tstat/uma:
    $ref: "./paths/tstat.yaml#/~1tstat~1uma"
  /tstat/pma:
    $ref: "./paths/tstat.yaml#/~1tstat~1pma"
  /tstat/remote_temp:
    $ref: "./paths/tstat.yaml#/~1tstat~1remote_temp"
```

- [x] **Step 4: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

- [x] **Step 5: Verify the path count**

Run: `npm run bundle > $null 2>&1; (Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `7`

- [x] **Step 6: Commit**

```bash
git add docs/openapi/schemas/tstat.yaml docs/openapi/paths/tstat.yaml docs/openapi/radiotherm.yaml
git commit -m "feat(spec): add tstat identity, LED, messaging area and remote temperature"
```

---

## Task 6: CT80-Rev-B-only settings, part 1

**Files:**
- Modify: `docs/openapi/schemas/tstat.yaml`
- Modify: `docs/openapi/paths/tstat.yaml`
- Modify: `docs/openapi/radiotherm.yaml`

Covers Tables 9, 10, 11, 12, 13, 14. Per PDF Table 32 all six features are absent on CT-30-based
hardware and on CT80 Revision A.

- [x] **Step 1: Append these schemas to `schemas/tstat.yaml`**

```yaml
ThermostatLock:
  type: object
  description: |
    Locks the thermostat's front panel. PDF Table 9.

    Lock mode 3 (utility lock) can only be set over the radio bus, so this read schema accepts it
    but the request schema `ThermostatLockUpdate` does not.
  properties:
    lock_mode:
      type: integer
      enum:
        - 0
        - 1
        - 2
        - 3
      description: |
        0 = lock disabled, 1 = partial lock, 2 = full lock, 3 = utility lock
        (radio only — not settable through this API).
  required:
    - lock_mode
  x-pdf-section: "2.2.8 / Table 9"

ThermostatLockUpdate:
  type: object
  required:
    - lock_mode
  description: |
    Sets the panel lock mode. PDF Table 9, POST column.

    Mode 3 (utility lock) is deliberately absent: the device sets it only over the radio bus, and a
    POST of 3 through this API is not a supported operation.
  properties:
    lock_mode:
      type: integer
      enum:
        - 0
        - 1
        - 2
      description: 0 = lock disabled, 1 = partial lock, 2 = full lock.
  x-pdf-section: "2.2.8 / Table 9"

SimpleMode:
  type: object
  description: Switches the thermostat between its standard and simplified interfaces.
  properties:
    simple_mode:
      type: integer
      enum:
        - 1
        - 2
      description: 1 = normal mode, 2 = simple mode.
  required:
    - simple_mode
  x-pdf-section: "2.2.9 / Table 10"

SaveEnergy:
  type: object
  required:
    - mode
    - type
  description: |
    Save-energy behaviour. PDF Table 11.

    `delta` is only meaningful when `mode` is 1 **and** `type` is 1. In that case it is a
    temperature delta from 1 to 9 degrees in 0.5-degree steps. This conditional range is
    deliberately not expressed as an OpenAPI `if`/`then`; see the property description.
  properties:
    mode:
      allOf:
        - $ref: "./primitives.yaml#/EnabledFlag"
      description: 0 = save energy disabled, 1 = enabled.
    type:
      type: integer
      enum:
        - 1
        - 2
        - 3
      description: |
        1 = adjust target by delta, 2 = go to the least consuming point in the running program,
        3 = save energy to an absolute setpoint.
    delta:
      type: number
      minimum: 1
      maximum: 9
      multipleOf: 0.5
      description: |
        Temperature delta applied when `mode` is 1 and `type` is 1.

        Only *used* in that combination; the bounds above apply whenever it is used. Range 1 to 9
        degrees in 0.5-degree steps. Ignored otherwise.
  x-pdf-section: "2.2.10 / Table 11"

TempSwing:
  type: object
  description: |
    Temperature swing — how far the room may drift from target before the HVAC stage cycles.
  properties:
    tswing:
      type: number
      minimum: 0.5
      maximum: 3.0
      multipleOf: 0.5
      description: Swing in degrees Fahrenheit, 0.5 to 3.0 in 0.5-degree steps.
  required:
    - tswing
  x-pdf-section: "2.2.11 / Table 12"

NightLight:
  type: object
  description: |
  description: Display backlight intensity.
  properties:
    intensity:
      type: integer
      enum:
        - 0
        - 1
        - 2
        - 3
        - 4
      description: 0 = off, 1 = 25%, 2 = 50%, 3 = 75%, 4 = 100%.
  required:
    - intensity
  x-pdf-section: "2.2.12 / Table 13"

TempDifferential:
  type: object
  description: |
    Temperature differential for heat or cool. PDF Table 14.

    Served at `/tstat/heat` and `/tstat/cool` respectively. Both endpoints use this schema.
  properties:
    temp_diff:
      type: number
      minimum: 2.0
      maximum: 6.0
      multipleOf: 1.0
      description: Differential in degrees Fahrenheit, 2.0 to 6.0 in 1.0-degree steps.
  required:
    - temp_diff
  x-pdf-section: "2.2.13 / Table 14"
```

- [x] **Step 2: Append these operations to `paths/tstat.yaml`**

```yaml
/tstat/lock:
  get:
    operationId: getTstatLock
    summary: Get panel lock mode
    description: Reports whether and how the thermostat's front panel is locked.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current lock mode.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/ThermostatLock"
  post:
    operationId: setTstatLock
    summary: Set panel lock mode
    description: Locks the front panel. Mode 3 (utility lock) cannot be set here; it is radio-only.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/ThermostatLock"
    responses:
      "200":
        description: Lock mode set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/simple_mode:
  get:
    operationId: getSimpleMode
    summary: Get simple mode
    description: Reports whether the thermostat is in standard or simplified mode.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current mode.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/SimpleMode"
  post:
    operationId: setSimpleMode
    summary: Set simple mode
    description: Switches the thermostat between its standard and simplified interfaces.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/SimpleMode"
    responses:
      "200":
        description: Mode set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/save_energy:
  get:
    operationId: getSaveEnergy
    summary: Get save-energy configuration
    description: Reports the save-energy mode, type and delta.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current configuration.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/SaveEnergy"
  post:
    operationId: setSaveEnergy
    summary: Set save-energy configuration
    description: Configures save-energy behaviour. `delta` is only used when mode is 1 and type is 1.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/SaveEnergy"
    responses:
      "200":
        description: Configuration set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/tswing:
  get:
    operationId: getTempSwing
    summary: Get temperature swing
    description: Reports how far the room may drift from target before the HVAC cycles.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current swing.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/TempSwing"
  post:
    operationId: setTempSwing
    summary: Set temperature swing
    description: Sets the temperature swing, 0.5 to 3.0 °F in 0.5-degree steps.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/TempSwing"
    responses:
      "200":
        description: Swing set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/night_light:
  get:
    operationId: getNightLight
    summary: Get night light intensity
    description: |
      Reports the configured backlight intensity. Returns the last-set value even when the light is
      off, so a non-zero value does not imply the light is on.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current intensity.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/NightLight"
  post:
    operationId: setNightLight
    summary: Set night light intensity
    description: Sets the display backlight intensity.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/NightLight"
    responses:
      "200":
        description: Intensity set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/heat:
  get:
    operationId: getHeatDifferential
    summary: Get heating temperature differential
    description: Reports the temperature differential used for heating.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current differential.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/TempDifferential"
  post:
    operationId: setHeatDifferential
    summary: Set heating temperature differential
    description: Sets the heating differential, 2.0 to 6.0 °F in 1.0-degree steps.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/TempDifferential"
    responses:
      "200":
        description: Differential set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/cool:
  get:
    operationId: getCoolDifferential
    summary: Get cooling temperature differential
    description: Reports the temperature differential used for cooling.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current differential.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/TempDifferential"
  post:
    operationId: setCoolDifferential
    summary: Set cooling temperature differential
    description: Sets the cooling differential, 2.0 to 6.0 °F in 1.0-degree steps.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/TempDifferential"
    responses:
      "200":
        description: Differential set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
```

- [x] **Step 3: Wire the new paths into the root document**

Add to the `paths:` block in `radiotherm.yaml`:

```yaml
  /tstat/lock:
    $ref: "./paths/tstat.yaml#/~1tstat~1lock"
  /tstat/simple_mode:
    $ref: "./paths/tstat.yaml#/~1tstat~1simple_mode"
  /tstat/save_energy:
    $ref: "./paths/tstat.yaml#/~1tstat~1save_energy"
  /tstat/tswing:
    $ref: "./paths/tstat.yaml#/~1tstat~1tswing"
  /tstat/night_light:
    $ref: "./paths/tstat.yaml#/~1tstat~1night_light"
  /tstat/heat:
    $ref: "./paths/tstat.yaml#/~1tstat~1heat"
  /tstat/cool:
    $ref: "./paths/tstat.yaml#/~1tstat~1cool"
```

- [x] **Step 4: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

- [x] **Step 5: Verify the path count**

Run: `npm run bundle > $null 2>&1; (Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `14`

- [x] **Step 6: Commit**

```bash
git add docs/openapi/schemas/tstat.yaml docs/openapi/paths/tstat.yaml docs/openapi/radiotherm.yaml
git commit -m "feat(spec): add lock, simple mode, save energy, swing, night light and differentials"
```

---

## Task 7: Timing, humidity and air-baffle resources

**Files:**
- Modify: `docs/openapi/schemas/tstat.yaml`
- Modify: `docs/openapi/paths/tstat.yaml`
- Modify: `docs/openapi/radiotherm.yaml`

Covers Tables 15, 16, 17, 18, 19, 20, 21, 22, 23.

Note the asymmetry: `/tstat/humidity` is **GET only**; every other resource here is GET+POST.

Table 23 defines three baffle modes but only 0 and 1 are writable — 2 is set by the radio bus. The
write schema therefore has a narrower enum than the read schema, which is why this task introduces
a State/Update pair rather than the single shared schema the other resources use.

- [x] **Step 1: Append these schemas to `schemas/tstat.yaml`**

```yaml
StageDelay:
  type: object
  description: Delay between HVAC stages.
  properties:
    stage_delay:
      type: integer
      minimum: 0
      maximum: 60
      description: Stage-to-stage delay in minutes, 0 to 60.
  required:
    - stage_delay
  x-pdf-section: "2.2.14 / Table 15"

FanCirculationTime:
  type: object
  description: How long the fan runs per circulation cycle.
  properties:
    fan_ctime:
      type: integer
      minimum: 1
      maximum: 9
      description: Fan circulation time in minutes, 1 to 9.
  required:
    - fan_ctime
  x-pdf-section: "2.2.15 / Table 16"

HumidityState:
  type: object
  description: |
    Current measured relative humidity. PDF Table 17.

    Read-only. To set a humidifier target, use `/tstat/thumidity`.
  properties:
    humidity:
      type: number
      minimum: 0
      maximum: 100
      description: Relative humidity as a percentage, 0 to 100.
  required:
    - humidity
  x-pdf-section: "2.2.16 / Table 17"

HumidifierSetpoint:
  type: object
  description: Humidifier target relative humidity.
  properties:
    thumidity:
      type: number
      minimum: 0
      maximum: 100
      description: Target relative humidity as a percentage, 0 to 100.
  required:
    - thumidity
  x-pdf-section: "2.2.17 / Table 18"

Humidifier:
  type: object
  description: How the humidifier runs.
  properties:
    humidifier_mode:
      type: integer
      enum:
        - 0
        - 1
        - 2
      description: 0 = off, 1 = run only with heat, 2 = run any time (runs the fan).
  required:
    - humidifier_mode
  x-pdf-section: "2.2.18 / Table 19"

Dehumidifier:
  type: object
  description: Built-in dehumidifier behaviour. PDF Table 20.
  properties:
    mode:
      type: integer
      enum:
        - 0
        - 1
        - 2
      description: 0 = off, 1 = on with fan, 2 = on without fan.
    setpoint:
      type: integer
      minimum: 20
      maximum: 90
      description: Target relative humidity as a percentage, 20 to 90.
  required:
    - mode
    - setpoint
  x-pdf-section: "2.2.19 / Table 20"

ExtDehumidifier:
  type: object
  description: |
    External dehumidifier behaviour. PDF Table 21.

    A separate resource from `Dehumidifier` with its own state; only the meaning of `mode` differs.
  properties:
    mode:
      type: integer
      enum:
        - 0
        - 1
        - 2
      description: 0 = off, 1 = humidistat with thermostat, 2 = always with AC.
    setpoint:
      type: integer
      minimum: 20
      maximum: 90
      description: Target relative humidity as a percentage, 20 to 90.
  required:
    - mode
    - setpoint
  x-pdf-section: "2.2.20 / Table 21"

TimeFormat:
  type: object
  description: Clock display format.
  properties:
    format:
      type: integer
      enum:
        - 1
        - 2
      description: 1 = 12-hour (AM/PM), 2 = 24-hour.
  required:
    - format
  x-pdf-section: "2.2.21 / Table 22"

AirBaffleUpdate:
  type: object
  description: |
    Sets the external air baffle position. PDF Table 23, POST column.

    PDF Table 23 also defines 2 (opened permanently), but that value is set by the radio bus only,
    so it is deliberately absent here. See `AirBaffleState` for the readable form, which can report
    all three values.
  properties:
    baffle_mode:
      type: integer
      enum:
        - 0
        - 1
      description: 0 = baffle closed, 1 = opened temporarily.
  required:
    - baffle_mode
  x-pdf-section: "2.2.22 / Table 23"

AirBaffleState:
  type: object
  description: |
    External air baffle position, as read. PDF Table 23.

    Differs from `AirBaffleUpdate` only in allowing 2 (opened permanently), which the device can report
    but which cannot be requested through this API.
  properties:
    baffle_mode:
      type: integer
      enum:
        - 0
        - 1
        - 2
      description: 0 = baffle closed, 1 = opened temporarily, 2 = opened permanently (radio only).
  required:
    - baffle_mode
  x-pdf-section: "2.2.22 / Table 23"
```

- [x] **Step 2: Append these operations to `paths/tstat.yaml`**

```yaml
/tstat/stage_delay:
  get:
    operationId: getStageDelay
    summary: Get HVAC stage delay
    description: Reports the delay between HVAC stages.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current delay.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/StageDelay"
  post:
    operationId: setStageDelay
    summary: Set HVAC stage delay
    description: Sets the stage-to-stage delay, 0 to 60 minutes.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/StageDelay"
    responses:
      "200":
        description: Delay set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/fan_ctime:
  get:
    operationId: getFanCirculationTime
    summary: Get fan circulation time
    description: Reports how long the fan runs per circulation cycle.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current circulation time.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/FanCirculationTime"
  post:
    operationId: setFanCirculationTime
    summary: Set fan circulation time
    description: Sets the fan circulation time, 1 to 9 minutes.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/FanCirculationTime"
    responses:
      "200":
        description: Circulation time set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/humidity:
  get:
    operationId: getHumidity
    summary: Get current humidity
    description: |
      Reports measured relative humidity.

      Read-only: this resource has no POST. To set a target, use `/tstat/thumidity`.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current humidity.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/HumidityState"

/tstat/thumidity:
  get:
    operationId: getHumidifierSetpoint
    summary: Get humidifier setpoint
    description: Reports the humidifier target relative humidity.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current setpoint.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/HumidifierSetpoint"
  post:
    operationId: setHumidifierSetpoint
    summary: Set humidifier setpoint
    description: Sets the humidifier target relative humidity, 0 to 100 percent.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/HumidifierSetpoint"
    responses:
      "200":
        description: Setpoint set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/humidifier:
  get:
    operationId: getHumidifier
    summary: Get humidifier mode
    description: Reports how the humidifier runs.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current humidifier mode.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/Humidifier"
  post:
    operationId: setHumidifier
    summary: Set humidifier mode
    description: Sets how the humidifier runs — off, only with heat, or any time (which runs the fan).
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/Humidifier"
    responses:
      "200":
        description: Mode set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/dehumidifier:
  get:
    operationId: getDehumidifier
    summary: Get dehumidifier configuration
    description: Reports the built-in dehumidifier mode and setpoint. CT80 Revision B only.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current configuration.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/Dehumidifier"
  post:
    operationId: setDehumidifier
    summary: Set dehumidifier configuration
    description: Sets the built-in dehumidifier mode and setpoint.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/Dehumidifier"
    responses:
      "200":
        description: Configuration set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/ext_dehumidifier:
  get:
    operationId: getExtDehumidifier
    summary: Get external dehumidifier configuration
    description: Reports the external dehumidifier mode and setpoint. CT80 Revision B only.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current configuration.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/ExtDehumidifier"
  post:
    operationId: setExtDehumidifier
    summary: Set external dehumidifier configuration
    description: Sets the external dehumidifier mode and setpoint.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/ExtDehumidifier"
    responses:
      "200":
        description: Configuration set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/time/format:
  get:
    operationId: getTimeFormat
    summary: Get clock display format
    description: Reports whether the clock displays 12-hour or 24-hour time.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current format.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/TimeFormat"
  post:
    operationId: setTimeFormat
    summary: Set clock display format
    description: Sets the clock to 12-hour (AM/PM) or 24-hour display.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/TimeFormat"
    responses:
      "200":
        description: Format set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"

/tstat/air_baffle:
  get:
    operationId: getAirBaffle
    summary: Get external air baffle mode
    description: Reports the external air baffle position.
    tags:
      - Thermostat
    responses:
      "200":
        description: Current baffle mode.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/AirBaffleState"
  post:
    operationId: setAirBaffle
    summary: Set external air baffle mode
    description: |
      Closes the baffle or opens it temporarily. Mode 2 (permanent) is radio-only and cannot be
      requested here.
    tags:
      - Thermostat
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/tstat.yaml#/AirBaffleUpdate"
    responses:
      "200":
        description: Baffle mode set.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
```

- [x] **Step 3: Wire the new paths into the root document**

Add to the `paths:` block in `radiotherm.yaml`:

```yaml
  /tstat/stage_delay:
    $ref: "./paths/tstat.yaml#/~1tstat~1stage_delay"
  /tstat/fan_ctime:
    $ref: "./paths/tstat.yaml#/~1tstat~1fan_ctime"
  /tstat/humidity:
    $ref: "./paths/tstat.yaml#/~1tstat~1humidity"
  /tstat/thumidity:
    $ref: "./paths/tstat.yaml#/~1tstat~1thumidity"
  /tstat/humidifier:
    $ref: "./paths/tstat.yaml#/~1tstat~1humidifier"
  /tstat/dehumidifier:
    $ref: "./paths/tstat.yaml#/~1tstat~1dehumidifier"
  /tstat/ext_dehumidifier:
    $ref: "./paths/tstat.yaml#/~1tstat~1ext_dehumidifier"
  /tstat/time/format:
    $ref: "./paths/tstat.yaml#/~1tstat~1time~1format"
  /tstat/air_baffle:
    $ref: "./paths/tstat.yaml#/~1tstat~1air_baffle"
```

- [x] **Step 4: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

- [x] **Step 5: Confirm every gated operation states its model support in prose**

`x-device-models` is machine-readable, but a human reading the rendered docs never sees it. Every
operation carrying that extension must also say so in its `description`. For the ten operations in
this task the sentences are:

| Operation | Sentence |
|---|---|
| `getStageDelay`, `setStageDelay` | Available on CT80 Revision B only; not on Revision A or CT-30-based hardware. |
| `getFanCirculationTime`, `setFanCirculationTime` | same |
| `getHumidifierSetpoint`, `setHumidifierSetpoint` | same |
| `getHumidifier`, `setHumidifier` | same |
| `getDehumidifier`, `setDehumidifier` | same |
| `getExtDehumidifier`, `setExtDehumidifier` | same |
| `getTimeFormat`, `setTimeFormat` | same |
| `getAirBaffle`, `setAirBaffle` | same |
| `getHumidity` | Available on CT80 Revision A and Revision B, but not on CT-30-based hardware. |

Run: `npm run bundle > $null 2>&1`
Then confirm no gated operation is missing the prose:

```powershell
python -c "import yaml;b=yaml.safe_load(open('docs/openapi/dist/radiotherm.bundled.yaml',encoding='utf-8'));p=b['paths'];g=[(k,m) for k,v in p.items() for m,o in v.items() if m in('get','post') and 'x-device-models' in o];print(len(g), sum(1 for k,m in g if 'Available on CT80' not in (p[k][m].get('description') or '')))"
```

Expected: `31 0` — 31 gated operations across the whole file so far, none missing the sentence.

- [x] **Step 6: Verify the path count**

Run: `(Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `23`

- [x] **Step 7: Commit**

```bash
git add docs/openapi/schemas/tstat.yaml docs/openapi/paths/tstat.yaml docs/openapi/radiotherm.yaml
git commit -m "feat(spec): add timing, humidity and air baffle resources"
```

---

## Task 8: HVAC settings — the `oneOf` for two hardware shapes

**Files:**
- Create: `docs/openapi/schemas/hvac.yaml`
- Modify: `docs/openapi/paths/tstat.yaml`
- Modify: `docs/openapi/radiotherm.yaml`

Covers Tables 24 and 25. This is the only `oneOf` over two object shapes in the document.

- [x] **Step 1: Create `schemas/hvac.yaml`**

```yaml
HvacSettingsCt30:
  type: object
  description: |
    HVAC hardware configuration on 3M-50 / CT-30 hardware. PDF Table 24.

    A single `hvac_code` encodes the stage counts. CT80 replaces this with explicit
    `heat_stages` / `cool_stages` / `aux_stages`; see `HvacSettingsCt80`.

    Read-only. Available on CT-30-based hardware only.
  properties:
    pump:
      type: integer
      enum:
        - 1
        - 2
      description: 1 = Normal, 2 = heat pump.
    aux_type:
      type: integer
      enum:
        - 1
        - 2
      description: |
        If Normal: 1 = heat source is gas, 2 = heat source is electric.
        If heat pump: 1 = auxiliary is gas, 2 = auxiliary is electric.
    hvac_code:
      type: integer
      enum:
        - 1
        - 2
        - 3
        - 4
        - 5
        - 10
        - 11
        - 12
      description: |
        Encoded stage configuration.

        For Normal: 1 = 1 stage heat / 1 stage cool, 2 and 4 = 2 stage heat / 1 stage cool,
        3 and 5 = 2 stage heat / 2 stage cool.

        For heat pump: 10 and 11 = 1 stage pump / 1 stage aux, 12 = 1 stage pump / no aux.

        A value of `-1` means the device failed to read the value. Treat it as a failure, not as a
        code. `-1` is not a member of the enum.
      x-sentinel: -1
    aux_stages: false
    heat_stages: false
    cool_stages: false
  required:
    - pump
    - aux_type
    - hvac_code
  x-device-models:
    - CT30
  x-pdf-section: "2.2.23 / Table 24"

HvacSettingsCt80:
  type: object
  description: |
    HVAC hardware configuration on CT80 hardware. PDF Table 25.

    Explicit stage counts replace the CT-30's single `hvac_code`.

    Read-only. Available on CT80 Revision A and Revision B, but not on CT-30-based hardware.
  properties:
    pump:
      type: integer
      enum:
        - 1
        - 2
      description: 1 = Normal, 2 = heat pump.
    aux_stages:
      type: integer
      description: |
        If heat pump, the number of auxiliary stages. If Normal, the number of heat stages.

        A value of `-1` means the device failed to read the value. Treat it as a failure, not as a
        stage count.
      x-sentinel: -1
    aux_type:
      type: integer
      enum:
        - 1
        - 2
      description: |
        If Normal: 1 = heat source is gas, 2 = heat source is electric.
        If heat pump: 1 = auxiliary is gas, 2 = auxiliary is electric.
    heat_stages:
      type: integer
      description: |
        Number of heat pump stages.

        The PDF does not say what this reports when `pump` is 1 (Normal), where `aux_stages`
        already carries the heat-stage count.

        A value of `-1` means the device failed to read the value. Treat it as a failure, not as a
        stage count.
      x-sentinel: -1
    cool_stages:
      type: integer
      description: |
        Number of cool stages.

        A value of `-1` means the device failed to read the value. Treat it as a failure, not as a
        stage count.
      x-sentinel: -1
    hvac_code: false
  required:
    - pump
    - aux_stages
    - aux_type
    - heat_stages
    - cool_stages
  x-device-models:
    - CT80RevA
    - CT80RevB
  x-pdf-section: "2.2.23 / Table 25"

HvacSettings:
  description: |
    HVAC configuration, in whichever shape the hardware uses.

    A CT-30-based unit always includes `hvac_code`; a CT80 always includes `heat_stages`,
    `cool_stages` and `aux_stages`. The two shapes are distinguished by their required
    properties, not by a discriminator field — the device sends none.

    Each branch forbids the other's identifying fields, so a payload carrying both sets matches
    neither branch and fails validation rather than being silently classified as the wrong shape.
  oneOf:
    - $ref: "#/HvacSettingsCt30"
    - $ref: "#/HvacSettingsCt80"
  x-pdf-section: "2.2.23 / Tables 24-25"
```

- [x] **Step 2: Append the `/tstat/hvac_settings` operation to `paths/tstat.yaml`**

```yaml
/tstat/hvac_settings:
  get:
    operationId: getHvacSettings
    summary: Get HVAC hardware configuration
    description: |
      Reports the installed HVAC configuration.

      The response shape differs by hardware: CT-30-based units return `hvac_code`, while CT80
      returns explicit stage counts.

      Available on all supported hardware, but the shape differs by model.
    tags:
      - Thermostat
    responses:
      "200":
        description: HVAC configuration in whichever shape the hardware uses.
        content:
          application/json:
            schema:
              $ref: "../schemas/hvac.yaml#/HvacSettings"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
```

- [x] **Step 3: Wire the path into the root document**

Add to the `paths:` block in `radiotherm.yaml`:

```yaml
  /tstat/hvac_settings:
    $ref: "./paths/tstat.yaml#/~1tstat~1hvac_settings"
```

- [x] **Step 4: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

If Redocly reports `no-illogical-composition-keywords` against `HvacSettings`, confirm
`description` sits **above** `oneOf` in that schema, not as a sibling of the `$ref`s inside it.

- [x] **Step 5: Verify the path count**

Run: `npm run bundle > $null 2>&1; (Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `24`

- [x] **Step 6: Commit**

```bash
git add docs/openapi/schemas/hvac.yaml docs/openapi/paths/tstat.yaml docs/openapi/radiotherm.yaml docs/openapi/dist/radiotherm.bundled.yaml
git commit -m "feat(spec): add HVAC settings with CT30/CT80 oneOf union"
```

Note: `HvacSettings` is the only schema whose `x-pdf-section` names two tables. The final audit
(Task 14) greps for `Table N` to find each schema's counterpart, so it must special-case this one.

---

## Task 9: Schedule programming

**Files:**
- Create: `docs/openapi/schemas/program.yaml`
- Create: `docs/openapi/paths/program.yaml`
- Modify: `docs/openapi/radiotherm.yaml`

Covers Table 3. The body is an object keyed by day number, each value a flat array of
`[minute, setpoint, minute, setpoint, ...]` pairs.

**Day keys must be quoted.** `"0":` is a JSON Schema string key; `0:` is a YAML integer key and will
fail validation.

- [x] **Step 1: Create `schemas/program.yaml`**

```yaml
DaySchedule:
  type: array
  description: |
    One day's program: a flat sequence of alternating `minute` and `setpoint` values, in order.

    PDF Table 3 defines `a<i>` as an integer number of minutes from the start of the day and `b<i>`
    as the setpoint at that time in degrees Fahrenheit. JSON Schema cannot constrain alternating
    element types positionally, so `items` admits any number and the integer/floating distinction
    lives only in this description.

    The setpoint half is the same quantity as `Temperature`: degrees Fahrenheit with 0.5 °F
    resolution. The PDF does not say whether the `-1` read-failure sentinel described in §2.7.3
    can appear in a program array; treat a `-1` here as a failed read.

    For example `[390, 62.5, 1200, 61]` means "62.5 °F at 06:30, then 61 °F at 20:00". The array
    therefore always has an even number of elements.

    PDF Table 32 gives the number of settings per day: 4 on CT-30-based hardware (8 array
    elements), 7 on CT80 Revision A and B (14 array elements). There is no upper bound — PDF §1.2
    requires clients to "ignore any additional indices in the array that they are not aware of".
  minItems: 2
  items:
    type: number
  x-pdf-section: "2.2.3 / Tables 3, 32"

DayProgram:
  type: object
  minProperties: 1
  maxProperties: 1
  description: |
    A single day's program, keyed by day number. PDF Table 3.

    Table 3 defines the key as one of 0 through 6, representing mon through sun respectively.

    The key must equal the day in the URI. PDF §2.5.8 posts `{"1": [...]}` to
    `/tstat/program/cool/tue` and states: "the index and the day specified (Tuesday) in the URL
    must match." The PDF does not say what the device does when they differ.

    Exactly one of these seven keys is present. The schema constrains the count but not which key,
    and it does not reject unknown keys, so a misspelled or out-of-range day validates. Do not rely
    on validation to catch a mismatched key.
  properties:
    "0":
      $ref: "#/DaySchedule"
    "1":
      $ref: "#/DaySchedule"
    "2":
      $ref: "#/DaySchedule"
    "3":
      $ref: "#/DaySchedule"
    "4":
      $ref: "#/DaySchedule"
    "5":
      $ref: "#/DaySchedule"
    "6":
      $ref: "#/DaySchedule"
  x-pdf-section: "2.2.3 / Table 3"

WeekProgram:
  type: object
  description: |
    A full week's program for one mode, with every day 0 (Monday) through 6 (Sunday) present.

    Served by `GET /tstat/program/heat` and `GET /tstat/program/cool`, which PDF §2.2.3.2 describes
    as returning "all the attributes corresponding to the days of the week, from 0 to 6". There is
    no week-level POST; each day is written individually via `POST /tstat/program/{mode}/{day}`.
  properties:
    "0":
      $ref: "#/DaySchedule"
    "1":
      $ref: "#/DaySchedule"
    "2":
      $ref: "#/DaySchedule"
    "3":
      $ref: "#/DaySchedule"
    "4":
      $ref: "#/DaySchedule"
    "5":
      $ref: "#/DaySchedule"
    "6":
      $ref: "#/DaySchedule"
  required:
    - "0"
    - "1"
    - "2"
    - "3"
    - "4"
    - "5"
    - "6"
  x-pdf-section: "2.2.3 / Table 3"
```

- [x] **Step 2: Create `paths/program.yaml`**

```yaml
/tstat/program/{mode}:
  get:
    operationId: getWeekProgram
    summary: Get a whole-week program
    description: |
      Returns the complete weekly program for one mode, every day keyed 0 (Monday) through
      6 (Sunday).

      PDF §2.2.3.2 describes this as returning "all the attributes corresponding to the days of
      the week, from 0 to 6".
    tags:
      - Thermostat
    parameters:
      - name: mode
        in: path
        required: true
        description: Which program to read or write.
        schema:
          $ref: "../schemas/primitives.yaml#/ModeName"
    responses:
      "200":
        description: The weekly program.
        content:
          application/json:
            schema:
              $ref: "../schemas/program.yaml#/WeekProgram"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"

/tstat/program/{mode}/{day}:
  get:
    operationId: getDayProgram
    summary: Get a single-day program
    description: Returns the program for one day, keyed by that day's number.
    tags:
      - Thermostat
    parameters:
      - name: mode
        in: path
        required: true
        description: Which program to read or write.
        schema:
          $ref: "../schemas/primitives.yaml#/ModeName"
      - name: day
        in: path
        required: true
        description: Day of the week. `mon` is index 0, so `tue` is index 1.
        schema:
          $ref: "../schemas/primitives.yaml#/DayName"
    responses:
      "200":
        description: The day's program.
        content:
          application/json:
            schema:
              $ref: "../schemas/program.yaml#/DayProgram"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
  post:
    operationId: setDayProgram
    summary: Set a single-day program
    description: |
      Replaces one day's schedule. PDF §2.5.8 posts `{"1": [...]}` to
      `/tstat/program/cool/tue` and notes that "the index and the day specified (Tuesday) in the
      URL must match" — `tue` is day 1, so the key is 1.

      The PDF does not describe what the device does with a mismatched key, nor whether a POST
      replaces or merges an existing day's settings. Send the full day's settings and keep the key
      consistent with the URI.
    tags:
      - Thermostat
    parameters:
      - name: mode
        in: path
        required: true
        description: Which program to read or write.
        schema:
          $ref: "../schemas/primitives.yaml#/ModeName"
      - name: day
        in: path
        required: true
        description: Day of the week. `mon` is index 0, so `tue` is index 1.
        schema:
          $ref: "../schemas/primitives.yaml#/DayName"
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/program.yaml#/DayProgram"
    responses:
      "200":
        description: |
          The request was processed. Inspect the body: it is either `{"success": n}` or
          `{"error": -1}`. The device signals a rejected POST in the body, not with a status code.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
```

- [x] **Step 3: Wire both paths into the root document**

Add to the `paths:` block in `radiotherm.yaml`:

```yaml
  /tstat/program/{mode}:
    $ref: "./paths/program.yaml#/~1tstat~1program~1{mode}"
  /tstat/program/{mode}/{day}:
    $ref: "./paths/program.yaml#/~1tstat~1program~1{mode}~1{day}"
```

The `{` and `}` are literal in a `$ref` fragment; no escaping is required. This has been verified
against Redocly 2.87.0.

- [x] **Step 4: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

- [x] **Step 5: Verify the enum parameters resolved**

Run:

```powershell
npm run bundle > $null 2>&1
python -c "import yaml;b=yaml.safe_load(open('docs/openapi/dist/radiotherm.bundled.yaml',encoding='utf-8'));p=b['paths'];print(len(p));print(sorted(b['components']['schemas']['DayName']['enum']));print(sorted(b['components']['schemas']['DayProgram']['properties']))"
```

Expected: `26`, then `['fri', 'mon', 'sat', 'sun', 'thu', 'tue', 'wed']`, then `['0', '1', '2', '3', '4', '5', '6']`
? the day keys are **strings**, not integers. The bundler hoists `ModeName` and `DayName` into
`components/schemas`, so checking the parameter's `schema.enum` directly fails; read the component.

- [x] **Step 6: Verify the path count**

Run: `(Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `26`

- [x] **Step 7: Commit**

```bash
git add docs/openapi/schemas/program.yaml docs/openapi/paths/program.yaml docs/openapi/radiotherm.yaml docs/openapi/dist/radiotherm.bundled.yaml
git commit -m "feat(spec): add schedule program endpoints"
```

---
## Task 10: Wrapper-attested resources

**Files:**
- Modify: `docs/openapi/schemas/tstat.yaml`
- Modify: `docs/openapi/paths/tstat.yaml`
- Modify: `docs/openapi/radiotherm.yaml`

`/tstat/ttemp`, `/tstat/datalog` and `/tstat/power` are not in the PDF; they are attested only by
the `radiotherm` wrapper. Each carries `x-source`, `x-verification`, and a description saying so,
so a reader can weigh the claim.

- [x] **Step 1: Append these schemas to `schemas/tstat.yaml`**

```yaml
TtempState:
  type: object
  description: |
    Target temperature setpoints as read by the `radiotherm` Python wrapper.

    **Provenance:** not described in the PDF. The wrapper's `t_heat` and `t_cool` fields read from
    `/tstat/ttemp`, while the PDF documents `t_heat`/`t_cool` on `/tstat` itself. Both are modelled;
    this one is unverified against a live device. Marked `x-source: radiotherm-wrapper` and
    `x-verification: unconfirmed` so a reader can weigh the claim.

    The wrapper's `it_heat`/`it_cool` fields read this same resource and the same `t_heat`/`t_cool`
    envelope keys — only their POST name differs, so they add nothing here.

    No properties are `required` because the PDF's rule for `/tstat` (§2.6.3) is that only the
    setpoint for the active mode is present; the same is likely to hold here.
  properties:
    t_heat:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Target heat setpoint.
    t_cool:
      allOf:
        - $ref: "./primitives.yaml#/Temperature"
      description: Target cool setpoint.
  x-source: radiotherm-wrapper
  x-verification: unconfirmed

DatalogState:
  type: object
  description: |
    Runtime accumulation for today and yesterday.

    **Provenance:** not described in the PDF. The wrapper attests only that the endpoint exists
    (`datalog = ReadOnlyField('/tstat/datalog', None)`). The shape claim comes from a separate
    source: the cloud protocol's `datalog` response, captured in
    `references/radiothermostat_cloud/README.md` on 2018-12-16, which reports `today` and
    `yesterday` objects each holding `heat_runtime` and `cool_runtime` with `hour` and `minute`
    fields. The local resource may differ. Marked `x-source: radiotherm-wrapper` and
    `x-verification: unconfirmed` so a reader can weigh the claim.

    The wrapper reads this resource with no envelope key, so the whole response body is the
    payload. No envelope does not by itself imply an object — the cloud capture is what makes
    `object` the reasonable choice.

    No properties are declared. `additionalProperties: true` changes no validation, since an object
    with no declared properties already admits any key, but it steers generators toward a map type
    rather than an empty model.
  additionalProperties: true
  x-source: radiotherm-wrapper
  x-verification: unconfirmed

PowerState:
  type: object
  description: |
    Reported power state.

    **Provenance:** not described in the PDF. The wrapper exposes it read-only with the comment
    "This isn't documented. It might be postable, but I'm not going to try." Modelled as read-only.
    Marked `x-source: radiotherm-wrapper` and `x-verification: unconfirmed` so a reader can weigh
    the claim.

    The wrapper reads the `power` key out of the response body, so the payload is an object with a
    `power` property. Its type is unknown; `true` accepts any value without guessing one.
  properties:
    power: true
  x-source: radiotherm-wrapper
  x-verification: unconfirmed
```

- [x] **Step 2: Append these operations to `paths/tstat.yaml`**

```yaml
/tstat/ttemp:
  get:
    operationId: getTtemp
    summary: Get target temperature setpoints
    description: |
      Target setpoints as read by the `radiotherm` wrapper.

      **Not described in the PDF.** The PDF documents `t_heat`/`t_cool` as readable from `/tstat`.
      The wrapper reads them here instead. Unverified against a live device — prefer `/tstat` unless
      you have a reason not to. Carries `x-source: radiotherm-wrapper` and
      `x-verification: unconfirmed`.
    tags:
      - Thermostat
    responses:
      "200":
        description: Target setpoints.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/TtempState"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
    x-source: radiotherm-wrapper
    x-verification: unconfirmed

/tstat/datalog:
  get:
    operationId: getDatalog
    summary: Get heat and cool runtime accumulation, shape unverified
    description: |
      Runtime accumulation for today and yesterday.

      **Not described in the PDF.** The wrapper attests only that the endpoint exists; the shape
      evidence is the cloud protocol's `datalog` response. Unverified against a live device and
      treated as a loose object rather than a guessed schema. Carries
      `x-source: radiotherm-wrapper` and `x-verification: unconfirmed`.
    tags:
      - Thermostat
    responses:
      "200":
        description: Runtime accumulation. The shape is unverified — see `DatalogState`.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/DatalogState"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
    x-source: radiotherm-wrapper
    x-verification: unconfirmed

/tstat/power:
  get:
    operationId: getPower
    summary: Get reported power state
    description: |
      Reported power state, read-only.

      **Not described in the PDF.** The wrapper exposes it with a comment that it is undocumented
      and possibly writable. Modelled read-only; unverified against a live device. Carries
      `x-source: radiotherm-wrapper` and `x-verification: unconfirmed`.
    tags:
      - Thermostat
    responses:
      "200":
        description: Power state.
        content:
          application/json:
            schema:
              $ref: "../schemas/tstat.yaml#/PowerState"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
    x-source: radiotherm-wrapper
    x-verification: unconfirmed
```

- [x] **Step 3: Wire the new paths into the root document**

Add to the `paths:` block in `radiotherm.yaml`:

```yaml
  /tstat/ttemp:
    $ref: "./paths/tstat.yaml#/~1tstat~1ttemp"
  /tstat/datalog:
    $ref: "./paths/tstat.yaml#/~1tstat~1datalog"
  /tstat/power:
    $ref: "./paths/tstat.yaml#/~1tstat~1power"
```

- [x] **Step 4: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

- [x] **Step 5: Verify the provenance extensions survived bundling**

Run: `npm run bundle > $null 2>&1; (Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern "^\s+x-verification: unconfirmed").Count`
Expected: `6` — three schemas and three operations. The pattern is anchored to a YAML key so the
phrase's appearance in `info.description` prose is not counted.

- [x] **Step 6: Verify the path count**

Run: `(Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `29`

- [x] **Step 7: Commit**

```bash
git add docs/openapi/schemas/tstat.yaml docs/openapi/paths/tstat.yaml docs/openapi/radiotherm.yaml docs/openapi/dist/radiotherm.bundled.yaml
git commit -m "feat(spec): add wrapper-attested ttemp, datalog and power resources"
```

---

## Task 11: System resources

**Files:**
- Create: `docs/openapi/schemas/sys.yaml`
- Create: `docs/openapi/paths/sys.yaml`
- Modify: `docs/openapi/radiotherm.yaml`

Covers Tables 26–31, plus the deprecated `/sys/info`.

- [x] **Step 1: Create `schemas/sys.yaml`**

```yaml
SystemInfo:
  type: object
  description: |
    Device identity and firmware versions. PDF Table 26.

    Use `api_version` together with `/tstat/version` and `/tstat/model` to decide which features a
    unit supports.

    Table 26 writes the first field as `UUID` in prose but as `uuid` in its worked example; the
    example is followed here.
  properties:
    uuid:
      type: string
      description: Unique device identifier. The cloud protocol derives its encryption key from this.
      examples:
        - "0021e82d978f"
    api_version:
      type: integer
      description: System API version. This specification describes version 113.
      examples:
        - 113
    fw_version:
      type: string
      description: |
        WiFi module firmware version. Distinct from the thermostat firmware in `/tstat/model`.
      examples:
        - "1.04.64"
    wlan_fw_version:
      type: string
      description: Underlying WLAN firmware version from the WiFi certification documentation.
      examples:
        - "v10.105576"
  required:
    - uuid
    - api_version
  x-pdf-section: "2.3.1 / Table 26"

Services:
  type: object
  description: |
    Services announced by the device, and the handlers they expose. PDF Table 27.

    `httpd_handlers` lists every `/sys` URI but only the top-level URI of each other resource. This
    is the authoritative way to discover which resources a particular unit implements.

    Table 27 writes the first field as `services_names` in prose but as `service_names` in its
    worked example; the example is followed here.
  properties:
    service_names:
      type: array
      items:
        type: string
      description: Service names, as also announced over SSDP.
      examples:
        - - com.rtcoa.tstat:1.0
          - devices.controller.tstat:1.0
    httpd_handlers:
      allOf:
        - $ref: "./primitives.yaml#/HttpdHandlers"
      description: Map of URI to `[get_allowed, post_allowed]`.
  required:
    - service_names
    - httpd_handlers
  x-pdf-section: "2.3.2 / Table 27"

SystemName:
  type: object
  description: |
    Descriptive name for the device. PDF Table 28.

    Section 2.5.11 gives the default: "thermostat-xy-za-bc", where xy-za-bc are the last six
    hexadecimal digits of the MAC address.
  properties:
    name:
      type: string
      description: Human-readable device name.
      examples:
        - tstat-livingroom
  required:
    - name
  x-pdf-section: "2.3.3 / Table 28"

SystemCommandUpdate:
  type: object
  description: |
    Issues a command to the system command handler. PDF Table 29.

    POST only. Table 29 says "Currently only 'reboot' command is supported" — the word "currently"
    is why `command` is a plain string rather than a `const`.
  properties:
    command:
      type: string
      description: The command to issue. Only `reboot` is currently supported.
  required:
    - command
  x-pdf-section: "2.3.4 / Table 29"

SystemMode:
  type: object
  description: |
    System operating mode. PDF Table 30.

    Table 30 states: "A POST with the value of mode as 0, resets the device back into provisioning
    mode." The PDF does not say what provisioning mode does to the stored network configuration;
    losing it is the usual consequence, not a documented one.
  properties:
    mode:
      type: integer
      enum:
        - 0
        - 1
      description: 0 = provisioning, 1 = normal.
  required:
    - mode
  x-pdf-section: "2.3.5 / Table 30"

NetworkConfig:
  type: object
  description: |
    WiFi network configuration. PDF Table 31.

    Read-only. API versions before 112 also returned the WiFi passphrase here; Table 31 says that
    was discontinued in later versions.
  properties:
    ssid:
      type: string
      description: SSID of the configured network.
    bssid:
      type: string
      description: BSSID of the configured network.
    channel:
      type: integer
      description: WLAN radio channel.
    security:
      type: integer
      description: |
        Security mode, as defined for `/sys/scan`. Table 31 gives no numeric mapping and `/sys/scan`
        is not documented in this PDF, so the values are not enumerated here.
    ip:
      type: integer
      enum:
        - 0
        - 1
      description: 0 = statically assigned address, 1 = DHCP.
    ipaddr:
      type: string
      description: IP address.
    ipmask:
      type: string
      description: Subnet mask.
    ipgw:
      type: string
      description: Default gateway.
    ipdns1:
      type: string
      description: Primary DNS server.
    ipdns2:
      type: string
      description: Secondary DNS server.
    rssi:
      type: string
      description: Signal strength. Table 31 types this as a String, not an integer.
  required:
    - ssid
  x-pdf-section: "2.3.6 / Table 31"

SystemInfoDeprecated:
  type: object
  deprecated: true
  description: |
    The legacy `/sys/info` resource, deprecated in PDF section 2.4.

    Section 2.4 lists it among the deprecated APIs and the PDF does not document its former response
    shape anywhere. Modelled as a loose object rather than a guess. Use `/sys` instead.
  additionalProperties: true
  x-pdf-section: "2.4"
```

- [x] **Step 2: Create `paths/sys.yaml`**

```yaml
/sys:
  get:
    operationId: getSystemInfo
    summary: Get basic system information
    description: |
      Returns device identity and firmware versions: `uuid`, `api_version`, `fw_version` and
      `wlan_fw_version`.

      The `uuid` is half the key material for the cloud protocol.
    tags:
      - System
    responses:
      "200":
        description: System information.
        content:
          application/json:
            schema:
              $ref: "../schemas/sys.yaml#/SystemInfo"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"

/sys/services:
  get:
    operationId: getSystemServices
    summary: Get the services list
    description: |
      Returns the service names the device announces, and the URIs it serves along with whether each
      allows GET and POST.

      This is the authoritative way to discover which resources a particular unit implements: PDF
      Table 27 lists every `/sys` URI but only the top-level URI of each other resource.
    tags:
      - System
    responses:
      "200":
        description: Available services and handlers.
        content:
          application/json:
            schema:
              $ref: "../schemas/sys.yaml#/Services"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"

/sys/name:
  get:
    operationId: getSystemName
    summary: Get system name
    description: Returns the descriptive device name.
    tags:
      - System
    responses:
      "200":
        description: The system name.
        content:
          application/json:
            schema:
              $ref: "../schemas/sys.yaml#/SystemName"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
  post:
    operationId: setSystemName
    summary: Set system name
    description: Sets the descriptive device name.
    tags:
      - System
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/sys.yaml#/SystemName"
    responses:
      "200":
        description: |
          The request was processed. Inspect the body: it is either `{"success": n}` or
          `{"error": -1}`. The device signals a rejected POST in the body, not with a status code.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"

/sys/command:
  post:
    operationId: postSystemCommand
    summary: Issue a system command
    description: |
      Issues a command to the system command handler. Only `reboot` is currently supported.

      POST only; there is no GET.
    tags:
      - System
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/sys.yaml#/SystemCommandUpdate"
    responses:
      "200":
        description: |
          The request was processed. Inspect the body: it is either `{"success": n}` or
          `{"error": -1}`. The device signals a rejected POST in the body, not with a status code.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"

/sys/mode:
  get:
    operationId: getSystemMode
    summary: Get system operating mode
    description: Reports whether the device is in provisioning mode or normal operation.
    tags:
      - System
    responses:
      "200":
        description: Current mode.
        content:
          application/json:
            schema:
              $ref: "../schemas/sys.yaml#/SystemMode"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
  post:
    operationId: setSystemMode
    summary: Set system operating mode
    description: |
      **POSTing `{"mode": 0}` resets the device into WiFi provisioning mode.** PDF Table 30 states
      this reset but not its effect on the stored network configuration; losing it is the usual
      consequence, not a documented one. Set mode 1 to return to normal operation.
    tags:
      - System
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/sys.yaml#/SystemMode"
    responses:
      "200":
        description: |
          The request was processed. Inspect the body: it is either `{"success": n}` or
          `{"error": -1}`. The device signals a rejected POST in the body, not with a status code.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"

/sys/network:
  get:
    operationId: getSystemNetwork
    summary: Get network configuration
    description: |
      Returns the WiFi configuration: SSID, BSSID, channel, security mode, IP configuration and
      signal strength.

      Read-only. API versions before 112 also returned the WiFi passphrase; Table 31 says that was
      discontinued in later versions.
    tags:
      - System
    responses:
      "200":
        description: Network configuration.
        content:
          application/json:
            schema:
              $ref: "../schemas/sys.yaml#/NetworkConfig"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"

/sys/info:
  get:
    operationId: getSystemInfoDeprecated
    summary: Get legacy system information
    description: |
      Deprecated in PDF section 2.4 and replaced by `/sys`.

      Its former response shape is not documented anywhere in the PDF. Modelled as a loose object
      rather than a guess.
    deprecated: true
    tags:
      - System
    responses:
      "200":
        description: Legacy system information, shape undocumented.
        content:
          application/json:
            schema:
              $ref: "../schemas/sys.yaml#/SystemInfoDeprecated"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
```

- [x] **Step 3: Wire the new paths into the root document**

Add to the `paths:` block in `radiotherm.yaml`:

```yaml
  /sys:
    $ref: "./paths/sys.yaml#/~1sys"
  /sys/services:
    $ref: "./paths/sys.yaml#/~1sys~1services"
  /sys/name:
    $ref: "./paths/sys.yaml#/~1sys~1name"
  /sys/command:
    $ref: "./paths/sys.yaml#/~1sys~1command"
  /sys/mode:
    $ref: "./paths/sys.yaml#/~1sys~1mode"
  /sys/network:
    $ref: "./paths/sys.yaml#/~1sys~1network"
  /sys/info:
    $ref: "./paths/sys.yaml#/~1sys~1info"
```

- [x] **Step 4: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

- [x] **Step 5: Verify the path count**

Run: `npm run bundle > $null 2>&1; (Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `36`

- [x] **Step 6: Commit**

```bash
git add docs/openapi/schemas/sys.yaml docs/openapi/paths/sys.yaml docs/openapi/radiotherm.yaml docs/openapi/dist/radiotherm.bundled.yaml
git commit -m "feat(spec): add system resources including deprecated /sys/info"
```

---
## Task 12: Cloud resources

**Files:**
- Create: `docs/openapi/schemas/cloud.yaml`
- Create: `docs/openapi/paths/cloud.yaml`
- Modify: `docs/openapi/radiotherm.yaml`

Covers the composite `/cloud` resource plus the deprecated `/cloud/url` and `/cloud/authkey`.

This is the part that matters if the goal is redirecting a device away from the dead vendor
service.

- [x] **Step 1: Create `schemas/cloud.yaml`**

```yaml
CloudConfigState:
  type: object
  description: |
    Current cloud reporting configuration.

    **Provenance:** the PDF names `/cloud` in `/sys/services`'s `httpd_handlers` and deprecates
    `/cloud/url` and `/cloud/authkey` in section 2.4, but never tabulates the composite resource's
    fields. The field list below comes from a captured CT-50 running firmware V1.94, recorded in
    `references/radiothermostat_cloud/README.md`. That is one device and one observation, not the
    CT80 this specification otherwise targets. Marked
    `x-source: radiothermostat-cloud-capture` and `x-verification: confirmed`.

    Redirecting a device to a local server is done by POSTing `url`, for example
    `{"url": "http://192.168.0.10:8080"}`. Restore the original with
    `{"url": "http://ws.radiothermostat.com/services.svc/StatIn"}`.

    **`authkey` is visible to any unauthenticated caller of this endpoint.** It is the sole secret
    from which the cloud protocol derives its encryption and MAC keys, and it is only 32 bits.

    No property is `required`: the capture is a single observation and the source does not say
    whether a device with reporting disabled omits `url` or `authkey`.
  properties:
    interval:
      type: integer
      description: Seconds between cloud POSTs. The capture shows 300.
      examples:
        - 300
    url:
      type: string
      description: |
        The URL the thermostat POSTs its state to. Not declared as `format: uri` — no source says
        the device validates the scheme, and a client that enforced it would reject a bare
        `host:port` value the device might accept.
      examples:
        - http://ws.radiothermostat.com/services.svc/StatIn
    status:
      type: integer
      description: |
        Cloud subsystem status as reported by the device. The capture shows 1; the source does not
        define the value's meaning.
    enabled:
      type: integer
      enum:
        - 0
        - 1
      description: 1 when cloud reporting is enabled, 0 when disabled.
    authkey:
      type: string
      description: |
        Provisioned authentication key. Nominally 8 characters, but the vendor server only ever
        issued hex strings, so the effective secret is 32 bits. Do not expose this in logs.
      examples:
        - "11223344"
    status_code:
      type: integer
      description: |
        HTTP status code from the last cloud POST attempt. The capture shows 200; the source does
        not define the field, so the name is the only evidence for what it reports.
      examples:
        - 200
  x-source: radiothermostat-cloud-capture
  x-verification: confirmed

CloudConfigUpdate:
  type: object
  minProperties: 1
  description: |
    Partial update of the cloud reporting configuration.

    The captured workflow posts only `url` and `enabled` — `{"url": "http://192.168.0.10:8080"}`,
    `{"enabled": 0}` and `{"enabled": 1}`. `interval` appears in the GET response but no source
    shows it being written locally, so it is deliberately absent here. Whether `authkey` is writable
    through this endpoint is also unconfirmed; the PDF deprecates the dedicated endpoint for it.
    Marked `x-source: radiothermostat-cloud-capture` and `x-verification: partial`.
  properties:
    url:
      type: string
      description: The URL the thermostat POSTs its state to.
    enabled:
      type: integer
      enum:
        - 0
        - 1
      description: 1 enables cloud reporting, 0 disables it.
  x-source: radiothermostat-cloud-capture
  x-verification: partial

CloudUrl:
  type: object
  deprecated: true
  description: |
    The cloud target URL, as its own resource. **Deprecated** in PDF section 2.4.

    Section 2.4 documents only the deprecation, not the resource's fields — the `url` shape here is
    inferred from the composite `/cloud` response. Use `/cloud` instead; the PDF's `httpd_handlers`
    example shows the device implements that.
  properties:
    url:
      type: string
      description: The URL the thermostat POSTs its state to.
  required:
    - url
  x-pdf-section: "2.4"

CloudAuthkey:
  type: object
  deprecated: true
  description: |
    The provisioned authentication key, as its own resource. **Deprecated** in PDF section 2.4.

    Section 2.4 documents only the deprecation, not the resource's fields — the `authkey` shape here
    is inferred from the composite `/cloud` response. Use `/cloud` instead. Treat any value here as
    a secret.
  properties:
    authkey:
      type: string
      description: Provisioned authentication key.
  required:
    - authkey
  x-pdf-section: "2.4"
```

- [x] **Step 2: Create `paths/cloud.yaml`**

```yaml
/cloud:
  get:
    operationId: getCloudConfig
    summary: Get cloud reporting configuration
    description: |
      Returns the interval, target URL, status, enabled flag, authentication key and last response
      status code.

      The `authkey` returned here is the sole secret behind the cloud protocol's encryption, and
      this endpoint has no authentication.
    tags:
      - Cloud
    responses:
      "200":
        description: Current cloud configuration.
        content:
          application/json:
            schema:
              $ref: "../schemas/cloud.yaml#/CloudConfigState"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
  post:
    operationId: updateCloudConfig
    summary: Update cloud reporting configuration
    description: |
      Changes where and how often the thermostat reports.

      - Redirect to a local server: `{"url": "http://192.168.0.10:8080"}`
      - Pause reporting: `{"enabled": 0}`
      - Resume reporting: `{"enabled": 1}`
      - Restore the vendor target: `{"url": "http://ws.radiothermostat.com/services.svc/StatIn"}`
    tags:
      - Cloud
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/cloud.yaml#/CloudConfigUpdate"
    responses:
      "200":
        description: |
          The request was processed. Inspect the body: it is either `{"success": n}` or
          `{"error": -1}`. The device signals a rejected POST in the body, not with a status code.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"

/cloud/url:
  get:
    operationId: getCloudUrl
    summary: Get cloud target URL
    description: Deprecated. Use `GET /cloud` instead.
    deprecated: true
    tags:
      - Cloud
    responses:
      "200":
        description: The cloud target URL.
        content:
          application/json:
            schema:
              $ref: "../schemas/cloud.yaml#/CloudUrl"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
  post:
    operationId: setCloudUrl
    summary: Set cloud target URL
    description: Deprecated. Use `POST /cloud` instead.
    deprecated: true
    tags:
      - Cloud
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/cloud.yaml#/CloudUrl"
    responses:
      "200":
        description: |
          The request was processed. Inspect the body: it is either `{"success": n}` or
          `{"error": -1}`. The device signals a rejected POST in the body, not with a status code.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"

/cloud/authkey:
  get:
    operationId: getCloudAuthkey
    summary: Get cloud authentication key
    description: Deprecated. Use `GET /cloud` instead.
    deprecated: true
    tags:
      - Cloud
    responses:
      "200":
        description: The authentication key. Treat it as a secret.
        content:
          application/json:
            schema:
              $ref: "../schemas/cloud.yaml#/CloudAuthkey"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
  post:
    operationId: setCloudAuthkey
    summary: Set cloud authentication key
    description: Deprecated. Use `POST /cloud` instead.
    deprecated: true
    tags:
      - Cloud
    requestBody:
      required: true
      content:
        application/json:
          schema:
            $ref: "../schemas/cloud.yaml#/CloudAuthkey"
    responses:
      "200":
        description: |
          The request was processed. Inspect the body: it is either `{"success": n}` or
          `{"error": -1}`. The device signals a rejected POST in the body, not with a status code.
        content:
          application/json:
            schema:
              $ref: "../schemas/responses.yaml#/PostResult"
      "404":
        $ref: "../schemas/responses.yaml#/NotFound"
```

- [x] **Step 3: Wire the new paths into the root document**

Add to the `paths:` block in `radiotherm.yaml`:

```yaml
  /cloud:
    $ref: "./paths/cloud.yaml#/~1cloud"
  /cloud/url:
    $ref: "./paths/cloud.yaml#/~1cloud~1url"
  /cloud/authkey:
    $ref: "./paths/cloud.yaml#/~1cloud~1authkey"
```

- [x] **Step 4: Run lint**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

- [x] **Step 5: Verify the path count reaches 39**

Run: `npm run bundle > $null 2>&1; (Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `39`

- [x] **Step 6: Verify the deprecated flags**

Run: `(Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern "deprecated: true").Count`
Expected: `9`. The nine are: `/cloud/url` GET, `/cloud/url` POST, `/cloud/authkey` GET,
`/cloud/authkey` POST, `/sys/info` GET, the `CloudUrl` schema, the `CloudAuthkey` schema, the
`SystemInfoDeprecated` schema, and the `t_type_post` property.

If the count is lower, a `deprecated` flag was dropped when a block was pasted.

- [x] **Step 7: Commit**

```bash
git add docs/openapi/schemas/cloud.yaml docs/openapi/paths/cloud.yaml docs/openapi/radiotherm.yaml docs/openapi/dist/radiotherm.bundled.yaml
git commit -m "feat(spec): add cloud resources including deprecated url and authkey"
```

---
## Task 13: README and AGENTS.md

**Files:**
- Create: `docs/openapi/README.md`
- Modify: `AGENTS.md` (the Build and test section)

- [x] **Step 1: Create `docs/openapi/README.md`**

```markdown
# Radio Thermostat OpenAPI specification

An OpenAPI 3.1.0 description of the thermostat's local REST API, transcribed from
[RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf](../RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf)
and cross-checked against the [radiotherm](https://github.com/mhrivnak/radiotherm) wrapper.

This describes the **local** API — plain HTTP with no authentication. It does not describe the
encrypted cloud push protocol. See
[`.github/skills/radiotherm-cloud-protocol/SKILL.md`](../../.github/skills/radiotherm-cloud-protocol/SKILL.md)
for that.

For the project's wider context and working style, see [`AGENTS.md`](../../AGENTS.md).

## Layout

- `radiotherm.yaml` — the entry point. Open this one.
- `paths/` — operation objects, grouped by subsystem (`tstat`, `program`, `sys`, `cloud`).
- `schemas/` — request and response bodies, plus the shared `primitives.yaml` and `responses.yaml`.
- `dist/radiotherm.bundled.yaml` — generated single file. Do not edit by hand.
- `dist/radiotherm.html` — generated by `preview`. Not committed; rebuild it when you want it.

## Commands

Run from the repository root, after `npm install`. Requires Node 20.19 or later.

| Command | Does |
|---|---|
| `npm run lint` | Validates the spec. Zero errors is the acceptance bar. |
| `npm run bundle` | Regenerates `dist/radiotherm.bundled.yaml`. Run after any change. |
| `npm run preview` | Writes a rendered `dist/radiotherm.html`. Static file — no server, no live reload. |

`lint` and `bundle` are the two that matter; `preview` is for reading the docs by hand.
`dist/radiotherm.bundled.yaml` is committed because it is the reviewable artifact;
`dist/radiotherm.html` is a build output and is gitignored.

## Conventions

- **The canonical primitives live in `schemas/primitives.yaml`** — `Temperature` (Fahrenheit, 0.5°
  resolution, `x-sentinel: -1`), `Tmode`, `Fmode`, `EnabledFlag`, `TimeOfDay`, `ProgramMode`,
  `ModeName`, `DayName`, `HttpdHandlers`. Change a unit or a sentinel there and every `$ref` follows.
- **A field that cannot `$ref` a primitive repeats `x-sentinel: -1` itself.** Eleven sites do: the
  `HvacSettings` stage counts and the `TstatState` integer state fields, plus the `multipleOf` on
  `SaveEnergy.delta`, `Tswing` and `TempDifferential`. Grep for `x-sentinel` before assuming the
  primitive is the only place.
- **`paths/*.yaml` never contain an inline `schema` holding a `type:`.** They `$ref` into `schemas/`.
- **`x-` extensions carry prose in the `description`.** A renderer that ignores extensions must still
  tell the reader the same thing. The six in use are `x-sentinel`, `x-implies-tmode`,
  `x-device-models`, `x-source`, `x-verification` and `x-pdf-section`; the last pins each schema or
  operation to the PDF table it came from, which is what makes the spec auditable against the
  source document.
- **Provenance is recorded.** `x-source` and `x-verification` mark anything not taken from the PDF:
  `radiotherm-wrapper` for the resources only the Python wrapper attests, and
  `radiothermostat-cloud-capture` for the `/cloud` fields, which come from a captured CT-50 rather
  than the PDF.
- **Deprecated operations carry `deprecated: true`.** Five are marked: `/sys/info`, `/cloud/url`
  (GET and POST) and `/cloud/authkey` (GET and POST).

## Why some lint rules are disabled

See the comments in [`redocly.yaml`](../../redocly.yaml). Four are off: `paths-kebab-case` and
`path-segment-plural`, because the device's URI space is `snake_case` and singular; and
`tags-alphabetical`, because tag order is meaningful; and `info-license`, because the vendor PDF
carries no licence to declare.

`operation-4xx-response` is deliberately **on**. Every one of the 62 operations documents a `404`,
which is the only status the PDF names anywhere.
```

- [x] **Step 2: Replace the Build and test section of `AGENTS.md`**

Replace this block:

```markdown
## Build and test

This repository is currently **documentation-only** — there is no package, no test suite, and no
build. Do not invent commands. When code is added, record the real commands here.
```

with:

```markdown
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
```

- [x] **Step 3: Verify the README's commands work as written**

Run: `npm run lint`
Expected: `Woohoo! Your API description is valid. 🎉`, exit 0.

Run: `npm run bundle`
Expected: `📦 Created a bundle for radiotherm.yaml at docs/openapi/dist/radiotherm.bundled.yaml`

- [x] **Step 4: Commit**

```bash
git add docs/openapi/README.md AGENTS.md
git commit -m "docs: document the OpenAPI spec and its commands"
```

---
## Task 14: Final audit against the PDF

**Files:**
- Modify: any file the audit shows is wrong

This is the task the design document calls out as making the spec auditable. Do it as a separate
pass, reading the PDF, not the spec.

- [x] **Step 1: Bundle so you are auditing the real artifact**

Run: `npm run bundle`
Expected: `📦 Created a bundle for radiotherm.yaml at docs/openapi/dist/radiotherm.bundled.yaml`

- [x] **Step 2: Verify every mapped schema exists**

```powershell
$b = Get-Content -Raw docs/openapi/dist/radiotherm.bundled.yaml
@(
  'ApiVersion','TstatState','TstatUpdate','DaySchedule','DayProgram','WeekProgram',
  'ThermostatModel','LedUpdate','UmaUpdate','PmaUpdate','RemoteTempState','RemoteTempUpdate',
  'ThermostatLock','SimpleMode','SaveEnergy','TempSwing','NightLight','TempDifferential',
  'StageDelay','FanCirculationTime','HumidityState','HumidifierSetpoint','Humidifier',
  'Dehumidifier','ExtDehumidifier','TimeFormat','AirBaffleState','AirBaffleUpdate','HvacSettingsCt30','HvacSettingsCt80',
  'HvacSettings','SystemInfo','Services','SystemName','SystemCommandUpdate','SystemMode',
  'NetworkConfig','SystemInfoDeprecated','CloudConfigState','CloudConfigUpdate','CloudUrl',
  'CloudAuthkey','Success','ErrorResponse','InvalidApiResponse','NotFound','Temperature','TimeOfDay',
  'ModeName','DayName','Tmode','Fmode','EnabledFlag','ProgramMode','HttpdHandlers',
  'TtempState','DatalogState','PowerState'
) | ForEach-Object {
  if ($b -notmatch "(?m)^\s{4}$_:\s*$") { "MISSING: $_" }
}
```

Expected: no output. Any `MISSING:` line means a table or primitive was skipped.

- [x] **Step 3: Confirm all 39 paths are present**

Run: `(Select-String -Path docs/openapi/dist/radiotherm.bundled.yaml -Pattern '^  /').Count`
Expected: `39`

- [x] **Step 4: Confirm no path file holds an inline typed schema**

```powershell
Select-String -Path docs/openapi/paths/*.yaml -Pattern '^\s+schema:\s*$' -Context 0,1 |
  Where-Object { $_.Context.PostContext -notmatch '\$ref' } |
  ForEach-Object { "$($_.Filename):$($_.LineNumber) has an inline schema" }
```

Expected: no output. Every `schema:` in a path file is followed by `$ref`.

- [x] **Step 5: Confirm each `x-` extension has a neighbouring description**

Manually open one file per extension and read the surrounding block:

- `x-sentinel` in `schemas/primitives.yaml` (on `Temperature`)
- `x-implies-tmode` in `schemas/tstat.yaml` (on `TstatUpdate.t_heat`)
- `x-device-models` in `schemas/tstat.yaml` (on `ThermostatLock`)
- `x-source` in `schemas/cloud.yaml` (on `CloudConfigState`)
- `x-verification` in `schemas/tstat.yaml` (on `TtempState`)
- `x-pdf-section` in `schemas/tstat.yaml` (on `ApiVersion`)
- `x-model-notes` — only if you added one; it is optional

For each, confirm a `description` appears in the same block. Fix any that do not.

- [x] **Step 6: Confirm no numeric limit contradicts the PDF**

Read `schemas/tstat.yaml` and check these five against PDF Tables 12, 14, 15, 16, 20:

| Schema | Field | Expected limit |
|---|---|---|
| `TempSwing` | `tswing` | 0.5 – 3.0, step 0.5 |
| `TempDifferential` | `temp_diff` | 2.0 – 6.0, step 1.0 |
| `StageDelay` | `stage_delay` | 0 – 60 |
| `FanCirculationTime` | `fan_ctime` | 1 – 9 |
| `Dehumidifier` / `ExtDehumidifier` | `setpoint` | 20 – 90 |

- [x] **Step 7: Run the final lint and commit**

Run: `npm run lint; echo "exit=$?"`
Expected: valid, `exit=0`

```bash
git add docs/openapi
git commit -m "chore(spec): final audit against the PDF table mapping"
```

---

## Verification checklist (run before declaring done)

- [ ] `npm run lint` exits 0 with no errors.
- [ ] `npm run bundle` regenerates `dist/radiotherm.bundled.yaml`, and it is committed.
- [ ] `npm run preview` renders without error; confirm the three tag groups appear.
- [ ] 39 paths present in the bundle.
- [ ] All 31 schema-bearing PDF tables have a named schema (Task 14 Step 2).
- [ ] Deprecated items carry `deprecated: true`: `/cloud/url` (both verbs), `/cloud/authkey` (both
      verbs), `/sys/info` (GET), `t_type_post` (property), and both `/cloud` schema types.
- [ ] Every path exists in the PDF, or carries `x-source` naming the non-PDF source that attests it
(`radiotherm-wrapper` for the wrapper-attested paths, `radiothermostat-cloud-capture` for `/cloud`).
- [ ] `AGENTS.md` Build and test section lists the three real commands.
- [ ] `docs/openapi/README.md` commands all work as written.

## Known deliberate deviations from the PDF

Record these in review so they are not "fixed" later:

1. **`time` uses `hour`/`minute`**, not the PDF prose's `hours`/`minutes`. Every worked example and
   every cloud capture uses the singular form.
2. **`/tstat/ttemp` is included**, though the PDF documents `t_heat`/`t_cool` on `/tstat`. Both are
   modelled; `ttemp` is marked unverified.
3. **`/tstat/datalog` and `/tstat/power` are included as loose objects**, because the only evidence
   for their shape is indirect. A guessed schema would be worse than an honest `true`.
4. **`SaveEnergy.delta`'s conditional range is prose, not `if`/`then`.** The restriction only applies
   when `mode == 1` and `type == 1`, and encoding it would make the rendered docs unreadable.
5. **`paths-kebab-case` and `path-segment-plural` are disabled**, because the device's URI space is
   `snake_case` and singular. This is not laziness; any other choice produces a spec that does not
   describe the device.
6. **`/cloud` is modelled from a live device**, not the PDF, which names the resource but never
   tabulates it. This is flagged `x-source: radiothermostat-cloud-capture` with
`x-verification: confirmed`, because the evidence is a third-party capture rather than an
observation of a live device.
