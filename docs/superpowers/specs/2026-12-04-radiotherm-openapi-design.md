# Radio Thermostat Local API — OpenAPI Specification Design

**Date:** 2026-12-04
**Status:** Approved for planning
**Source document:** [RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf](../../RadioThermostat_CT50_Honeywell_Wifi_API_V1.3.pdf)
**Corroborating source:** [mhrivnak/radiotherm](https://github.com/mhrivnak/radiotherm) (the Python wrapper Home Assistant uses)

## 1. Purpose

Translate the Radio Thermostat local REST API into an OpenAPI 3.1.0 specification.

The primary consumer is **human-readable documentation** rendered by a tool such as Redoc or
Swagger UI. The secondary consumer is a **machine-parsable reference for AI models** researching
new implementations of this device — including someone building a replacement for the shut-down
`ws.radiothermostat.com` cloud service.

Direct client/server code generation is explicitly **not** a goal. This shapes the design: schema
clarity and domain accuracy are weighted above codegen ergonomics, and no construct is chosen
merely because a generator handles it well.

### Non-goals

- **Marvell SSDP service discovery.** UDP multicast to `239.255.255.250:1900`. Not HTTP; cannot be
  expressed in OpenAPI. Covered in prose only.
- **The cloud push protocol.** A separate, encrypted protocol already documented in
  [.github/skills/radiotherm-cloud-protocol](../../../.github/skills/radiotherm-cloud-protocol/SKILL.md).
- **A mock server implementation.** Out of scope.
- **Re-implementing the API in code.** This task produces a specification document only.

## 2. Scope

**Full coverage of the PDF**, including deprecated resources. Deprecated items carry
`deprecated: true` and remain fully described so a reader can understand existing deployments.

| Subsystem | Count | Resources |
|---|---|---|
| Thermostat | 24 | `/tstat`, `/tstat/version`, `/tstat/model`, `/tstat/led`, `/tstat/pma`, `/tstat/uma`, `/tstat/remote_temp`, `/tstat/lock`, `/tstat/simple_mode`, `/tstat/save_energy`, `/tstat/tswing`, `/tstat/night_light`, `/tstat/heat`, `/tstat/cool`, `/tstat/stage_delay`, `/tstat/fan_ctime`, `/tstat/humidity`, `/tstat/thumidity`, `/tstat/humidifier`, `/tstat/dehumidifier`, `/tstat/ext_dehumidifier`, `/tstat/time/format`, `/tstat/air_baffle`, `/tstat/hvac_settings` |
| Thermostat (program) | 2 | `/tstat/program/{mode}`, `/tstat/program/{mode}/{day}` |
| System | 7 | `/sys`, `/sys/services`, `/sys/name`, `/sys/command`, `/sys/mode`, `/sys/network`, `/sys/info` |
| Cloud | 3 | `/cloud`, `/cloud/url`, `/cloud/authkey` |
| **Wrapper-only** | **3** | `/tstat/ttemp`, `/tstat/datalog`, `/tstat/power` |

**Total: 39 paths** — 36 documented in the PDF, 3 attested only by the wrapper.

### Deprecated items

PDF §2.4 deprecates four things. Three are endpoints and one is a field:

| Item | Kind | Treatment |
|---|---|---|
| `/cloud/url` | path | `deprecated: true` on the GET and POST operations |
| `/cloud/authkey` | path | `deprecated: true` on the GET and POST operations |
| `/sys/info` | path | `deprecated: true` on the GET operation |
| `t_type_post` | property of `TstatState` | `deprecated: true` on the property |

§2.4 also retires a *behavior* — that POSTing `t_heat`/`t_cool` sets the absolute target
temperature on some firmware flavors. A behavior is not deprecated-able in OpenAPI; it is recorded
in the descriptions of `t_heat`, `t_cool`, and `t_type_post`, together with the instruction to
consult `t_type_post` to distinguish the two behaviors.

Deprecated items stay fully described. A reader maintaining an existing deployment still needs to
know what they do.

### Wrapper-only endpoints

`/tstat/ttemp`, `/tstat/datalog`, and `/tstat/power` appear in the `radiotherm` wrapper source but
not in the PDF. They are included and tagged `x-source: radiotherm-wrapper` with
`x-verification: unconfirmed`, because a reader relying on this spec against a live device needs
to know they exist and needs to know their provenance differs from everything else.

## 3. File layout

```
<repo root>/
├── package.json             # redocly scripts; see §9
├── .redocly.yaml            # lint config; see §9
└── docs/openapi/
    ├── radiotherm.yaml      # root: info, servers, tags, security, all $refs
    ├── paths/
    │   ├── tstat.yaml
    │   ├── program.yaml
    │   ├── sys.yaml
    │   └── cloud.yaml
    ├── schemas/
    │   ├── primitives.yaml
    │   ├── tstat.yaml
    │   ├── hvac.yaml
    │   ├── program.yaml
    │   ├── sys.yaml
    │   └── cloud.yaml
    ├── responses.yaml
    ├── README.md
    └── dist/
        └── radiotherm.bundled.yaml
```

`package.json` and `.redocly.yaml` sit at the repo root, not inside `docs/openapi/`, so `npx
redocly` resolves the config without a `--config` flag and `npm run lint` works from the repo
root.

### Boundary rules

1. **`paths/*.yaml` contain operation objects only.** No inline `schema:` definitions. A path file
   that grows a schema definition is a boundary violation.
2. **`schemas/*.yaml` never reference a path file.** The dependency graph is strictly one-way:
   `root → paths → schemas → primitives`.
3. **Only `radiotherm.yaml` holds `$ref`s that cross directories.** This keeps the graph a tree and
   makes `redocly bundle` trivially correct.
4. **Units live only in `primitives.yaml`.** `Temperature` states Fahrenheit, 0.5° resolution, and
   `x-sentinel: -1` exactly once; dozens of properties `$ref` it. Changing the sentinel story
   becomes a one-line edit.

## 4. Schema naming

One rule decides every name:

> **Apply a direction suffix only when the GET and POST field sets differ. No suffix means the
> resource accepts and returns the same shape.**

| Shape | Example resource | Schema name(s) |
|---|---|---|
| GET and POST field sets identical | `/tstat/lock`, `/tstat/tswing`, `/tstat/stage_delay` | `ThermostatLock`, `TempSwing`, `StageDelay` |
| POST accepts more than GET returns | `/tstat`, `/tstat/remote_temp` | `TstatState` + `TstatUpdate`, `RemoteTempState` + `RemoteTempUpdate` |
| POST only | `/tstat/led`, `/tstat/pma`, `/tstat/uma`, `/sys/command` | `LedUpdate`, `PmaUpdate`, `UmaUpdate`, `SystemCommandUpdate` |
| GET only | `/tstat/humidity`, `/sys`, `/sys/network`, `/tstat/hvac_settings` | `HumidityState`, `SystemInfo`, `NetworkConfig`, `HvacSettings` |

This yields roughly 45 named schemas. The suffix tells a reader whether a body round-trips without
consulting the PDF.

### Why explicit State/Update pairs instead of `readOnly`/`writeOnly`

`readOnly` and `writeOnly` are the idiomatic OpenAPI tool for one schema serving two directions.
They are deliberately **not** used here:

- A named `TstatUpdate` that lists exactly the POSTable fields is self-documenting. A
  `TstatState` decorated with `readOnly: true` requires the reader to already know the flag's
  meaning. Since the primary reader is a human and the secondary reader is a model with no priors
  about OpenAPI flag conventions, explicit wins.
- It costs repetition — `TstatUpdate` restates field descriptions that `TstatState` already has —
  and that repetition is accepted as the price of clarity.

### Union types

Two resources need `oneOf`:

- **`HvacSettings`** → `HvacSettingsCt30` (`pump`, `aux_type`, `hvac_code`) vs `HvacSettingsCt80`
  (`pump`, `aux_stages`, `aux_type`, `heat_stages`, `cool_stages`). The branch-distinguishing
  properties are listed in each branch's `required`, making the union unambiguous without
  inventing a discriminator property the device does not send.
- **`HttpdHandlers`** (inside `Services`) → an object whose keys are URI strings and whose values
  are `[get_allowed, post_allowed]` pairs. The value is modeled with
  `prefixItems: [integer, integer]` and `items: false`, which is the only way to keep the URI keys
  open (they legitimately vary by model and firmware) while fixing the tuple arity.

### Numeric constraints

Ranges from the PDF are encoded as `minimum`/`maximum`/`multipleOf`, because they change client
behavior and are cheap to encode correctly:

| Schema | Constraint |
|---|---|
| `TempSwing.tswing` | 0.5 – 3.0, step 0.5 °F |
| `StageDelay.stage_delay` | 0 – 60 minutes |
| `FanCirculationTime.fan_ctime` | 1 – 9 minutes |
| `Dehumidifier.setpoint`, `ExtDehumidifier.setpoint` | 20 – 90 %RH |
| `ThermostatLock.lock_mode` | enum 0–3 |
| `TimeFormat.format` | enum 1–2 |
| `NightLight.intensity` | enum 0–4 |

### Numeric constraints deliberately left in prose

`SaveEnergy.delta` is 1–9 in 0.5 steps **only when** `mode == 1` and `type == 1`. OpenAPI 3.1 can
express this with `if`/`then`, but doing so makes the rendered documentation unreadable and
invites an AI reader to mis-apply the range. It is described in the property's `description`
instead.

## 5. The `/tstat` composite resource

`/tstat` is the one resource that needs thought beyond a table transpose. It is the resource Home
Assistant polls, and it is the one where clients most often go wrong.

```yaml
TstatState:
  # GET /tstat — every readable field from PDF Table 2.
  # No `required`: fields can be absent or -1 per PDF §2.7.3.
  properties:
    temp, tmode, fmode, override, hold, t_heat, t_cool,
    it_heat, it_cool, a_heat, a_cool, a_mode, t_type_post,
    tstate, fstate, time, program_mode, ttarget

TstatUpdate:
  # POST /tstat — exactly the POSTable set from PDF Table 2.
  minProperties: 1
  properties:
    tmode, fmode, hold, t_heat, t_cool, it_heat, it_cool,
    a_heat, a_cool, a_mode, time, program_mode
```

Four decisions:

**`minProperties: 1` on `TstatUpdate`.** The PDF offers no construct for "a partial update" beyond
"some subset of these fields". `minProperties: 1` is the honest constraint: it forbids `{}` and
permits everything else. Which combinations are *meaningful* is not a schema constraint —
`{"hold": 1}` alone is valid, and `{"t_heat": 70}` alone is valid and implies `tmode: 1` — so that
knowledge lives in prose.

**No `required` and no `anyOf` dictionary of properties.** A required field would be a lie. An
`anyOf` across twelve properties produces 4095 branches, which destroys both the rendered docs and
a model's ability to read the spec.

**`x-implies-tmode` on the setpoint fields** encodes the coupling from PDF §2.6.3 declaratively.
In OpenAPI 3.1 a `$ref` may not be accompanied by sibling keywords, so the `allOf` wrapper below is
mandatory, not stylistic:

```yaml
t_heat:
  allOf: [{ $ref: '#/components/schemas/Temperature' }]
  x-implies-tmode: 1      # POST switches the thermostat to HEAT
t_cool:
  allOf: [{ $ref: '#/components/schemas/Temperature' }]
  x-implies-tmode: 2      # POST switches the thermostat to COOL
it_heat:
  allOf: [{ $ref: '#/components/schemas/Temperature' }]
  # no x-implies-tmode — does not change the operating mode
```

This single extension captures the most common client bug for this device, and it is otherwise
buried in a paragraph of §2.6.3 that readers skip.

**No `required` on `TstatState`.** The PDF's own error example is
`{"tmode": -1, "fmode": 2, "temp": -1, "hold": 1}`. Fields may be missing or may be `-1`.
Mandating presence would reject documented device behavior.

## 6. Error responses, authentication, servers

### Response shapes

Three distinct, all documented:

```yaml
Success:      { "success": 0 }                     # every successful POST
Error:        { "error": -1 }                      # missing field / bad POST data
InvalidApi:   { "error_msg": "Invalid HTTP API" }  # unknown URI
```

**The 404 discrepancy.** PDF §2.7.1 says an invalid URI returns a 404 **HTML** page; §2.7.2 shows
`{"error_msg": "Invalid HTTP API"}`. Both are documented behavior. The spec models a `404`
response with two content entries — `application/json` → `InvalidApi` and `text/html` → untyped
`string` — with a description noting the discrepancy. Simplifying to JSON-only would hide a real
behavior a client must handle.

**No 5xx responses are declared.** The PDF documents none. Inventing a `500` would be fabrication.
`info.description` states explicitly that no server-error contract exists, rather than leaving a
silent gap that a reader might mistake for an oversight.

**Firmware version notes.** Firmware ≤ 1.04.64 does not behave per this spec in two ways: it
returns a plain string `"Tstat Command Processed"` instead of JSON on a successful POST, and it
returns `{"success": 0}` even when a POST contains invalid fields. Both are recorded in the
`Success` response description.

### Authentication

`security: []` at the root, plus an explicit prose statement in `info.description`:

> The local API is completely unauthenticated. Any host on the local network can read state and
> control the thermostat. The cloud `authkey` is readable with an unauthenticated `GET /cloud`,
> which makes it a LAN-disclosable 32-bit secret.

This fact currently appears only in outside-project documentation. It is security-relevant to
anyone deploying on this API and belongs in the rendered docs.

### Servers

```yaml
servers:
  - url: http://{host}
    variables:
      host:
        default: 192.168.1.101
        description: Thermostat IP address or hostname
```

No `https` entry: the PDF documents no TLS and the device does not offer it.

## 7. The `-1` sentinel

PDF §2.7.3: any thermostat-specific value may transiently report `-1` to indicate a failed read.
Clients must raise, not coerce.

**Modeled as `x-sentinel: -1`,** on top of the plain JSON type — not as `oneOf` with a `const`, not
as `nullable`, not as prose only. This keeps generated types clean (`number` / `integer`) while
keeping the quirk machine-readable for linters and for an AI reader.

Placement is deliberate and not blanket:

- **Yes:** the `Temperature` primitive (one declaration covering all temperature fields), the
  integer state fields of `TstatState` (`tmode`, `fmode`, `tstate`, `fstate`, `ttarget`, `hold`,
  `override`), and the `HvacSettings` stage counts.
- **No:** `time`, `program_mode`, arrays, and every `Sys`/`Cloud` field. The PDF gives no sentinel
  for these, and claiming one would assert behavior the document does not state. This is why
  `CloudConfigState.enabled` and `CloudConfigUpdate.enabled` declare `integer` + `enum [0, 1]`
  directly instead of reusing the `EnabledFlag` primitive, which carries `x-sentinel: -1`.

## 8. Device-model gating

PDF Table 32 lists which features exist on which hardware. That matrix is the single biggest
hazard for a new implementer: `POST /tstat/dehumidifier` against a CT80 Rev A fails silently rather
than erroring, and `fmode: 1` (Auto/Circulate) is rejected on a CT-30. A prose table buried on
page 21 is not discoverable.

`x-device-models` makes it machine-readable. Smallest supported set wins — it is on the operation
or the property, never both, except where a property is gated within an ungated resource:

```yaml
/tstat/dehumidifier:
  get:
    x-device-models: [CT80RevB]     # ← gate the operation
```

```yaml
Fmode:
  type: integer
  enum: [0, 1, 2]
  x-device-models: [CT80RevA, CT80RevB]   # ← value 1 unavailable on CT-30
```

Model identifiers match the `radiotherm` class names, so a reader can cross-reference:

| Identifier | Covers |
|---|---|
| `CT30` | CT-30, 3M-50, CT-50 (all share the CT-30 feature set per Table 32) |
| `CT80RevA` | CT80 Revision A |
| `CT80RevB` | CT80 Revision B, including B1/B2 |

### The gating matrix

| Feature | `CT30` | `CT80RevA` | `CT80RevB` |
|---|---|---|---|
| `fmode: 1` (Auto/Circulate) | no | yes | yes |
| `tmode: 3` (Auto) | no | yes | yes |
| `it_heat` / `it_cool` / `ttarget` in AUTO | no | no | yes |
| Program settings per day | 4 | 7 | 7 |
| `override` reported correctly after temp target | no | yes | yes |
| `/tstat/humidifier`, `/tstat/thumidity`, `/tstat/humidity` | no | yes | yes |
| `/tstat/dehumidifier`, `/tstat/ext_dehumidifier` | no | no | yes |
| `program_mode` | no | no | yes |
| `/tstat/lock`, `/tstat/simple_mode`, `/tstat/save_energy`, `/tstat/tswing`, `/tstat/night_light`, `/tstat/heat`, `/tstat/cool`, `/tstat/stage_delay`, `/tstat/fan_ctime`, `/tstat/time/format`, `/tstat/air_baffle` | no | no | yes |
| `/tstat/hvac_settings` shape | `HvacSettingsCt30` | `HvacSettingsCt80` | `HvacSettingsCt80` |

Three rows need care because they are not simple presence/absence:

- **Program settings per day** is a count, not a boolean. Modeled as prose on `DaySchedule` citing
  Table 32's 4 / 7 / 7 counts, with **no `maxItems` ceiling**: PDF §1.2 requires clients to "ignore
  any additional indices in the array that they are not aware of", so any ceiling would reject the
  forward-compatible responses the document promises. `minItems: 2` is the only bound, and it
  merely rejects a degenerate empty day.
- **`override` reporting** is a firmware defect on CT-30, not a schema difference. Recorded in the
  `override` property description. It does not change the type.
- **`hvac_settings`** changes *shape*, so it is handled by the `oneOf` in §4 and the
  `x-device-models` extension merely restates which branch applies.

### Schema-level gating

Where an entire schema is model-specific (`HvacSettingsCt30`), the extension goes on the schema
rather than on every property. Where a resource is model-gated, it goes on the operation — never on
the path item, since `deprecated` and other path-level keys would apply to all methods and the gate
is about the resource, not the verb.

### Every extension carries prose

`x-` extensions vanish in renderers that do not understand them. Every one of the seven used in
this spec — `x-sentinel`, `x-implies-tmode`, `x-device-models`, `x-source`, `x-verification`,
`x-pdf-section`, `x-model-notes` — is always accompanied by a `description` stating the same
information in prose. The extension exists so tooling can act on it; the description exists so a
reader never has to.

`x-pdf-section` pins each schema and operation to its originating PDF table or section number.
This is the mechanism that makes §10 step 4 auditable: a reviewer can walk the 25 PDF tables and
find their `x-pdf-section` counterparts.

## 9. Provenance, conflicts, and validation

### Known conflicts with the PDF

Three conflicts are recorded rather than silently resolved:

| Item | PDF says | Evidence says | Resolution |
|---|---|---|---|
| `time` field names | prose: `hours`, `minutes` | every example and every cloud payload: `hour`, `minute` | use `hour`/`minute`; note the prose discrepancy |
| where `t_heat`/`t_cool` are read | `/tstat` | `radiotherm` reads `/tstat/ttemp` | model both; `/tstat/ttemp` marked `x-source: radiotherm-wrapper` |
| `datalog` shape | not mentioned | cloud protocol has a `today`/`yesterday` runtime shape, unverified locally | `/tstat/datalog` included as an open `object` with `x-verification: unconfirmed` |

Per the project's working style, every such claim cites its source in the surrounding description.

### Extra endpoints from the wrapper

`/tstat/ttemp`, `/tstat/datalog`, `/tstat/power`. See §2 for treatment. Omitting them would
produce a spec that silently fails to explain real traffic.

### Validation and tooling

Redocly CLI, pinned through a repo-root `package.json`:

```json
"scripts": {
  "lint":    "redocly lint docs/openapi/radiotherm.yaml",
  "bundle":  "redocly bundle docs/openapi/radiotherm.yaml -o docs/openapi/dist/radiotherm.bundled.yaml",
  "preview": "redocly preview-docs docs/openapi/radiotherm.yaml"
}
```

`.redocly.yaml` disables exactly the rules that contradict the device, each with an inline comment
explaining why:

| Rule | Disabled because |
|---|---|
| `paths-kebab-case` | the device uses snake_case: `/tstat/air_baffle`, `/tstat/save_energy`, `/tstat/fan_ctime`, `/tstat/hvac_settings`, `/tstat/remote_temp`, `/tstat/stage_delay`, `/tstat/simple_mode`, `/tstat/night_light`, `/tstat/ext_dehumidifier` |
| `path-segment-plural` | `/tstat` and `/sys` are singular by definition |
| `tags-alphabetical` | tag order is meaningful here: Thermostat → System → Cloud |
| `operation-4xx-response` | the device returns 404, not 4xx JSON, for bad requests |

Kept on: `struct`, `no-unresolved-refs`, `operation-summary`, `operation-description`,
`operation-operationId`, `operation-operationId-unique`, `operation-operationId-url-safe`,
`tag-description`, `operation-tag-defined`, `no-ambiguous-paths`, `no-identical-paths`,
`no-invalid-media-type-examples`, `no-invalid-schema-examples`, `component-name-unique`.

`dist/radiotherm.bundled.yaml` is committed so a single-file artifact exists for consumers that
cannot resolve `$ref`.

### Root `info.description` contents

The root description is load-bearing documentation, not boilerplate. It carries:

1. The `-1` sentinel rule.
2. The forward-compatibility contract from PDF §1.2 — field order is not significant, unknown
   fields must be ignored, array columns must be located by header name rather than position.
3. The client guideline from §2.6 — **no chunked transfer encoding**, `Content-Length` required,
   and the web server is **single-threaded** so one slow request blocks all others.
4. The `t_heat`/`t_cool` ⇒ `tmode` coupling, and the `it_heat`/`it_cool` alternative.
5. The firmware quirk that setting the device time clears `hold`.
6. That the API is unauthenticated.
7. That no server-error contract exists.

## 10. Verification

`redocly lint` passing with zero errors is the acceptance test. There is no runtime and no unit
test to write.

Verification steps before the task is called done:

1. `npm run lint` → 0 errors.
2. `npm run bundle` → produces `dist/radiotherm.bundled.yaml`, and `no-unresolved-refs` is clean.
3. `npm run preview` → renders; all 39 paths visible with descriptions.
4. Spot-check against the PDF: every one of the 25 PDF data-representation tables has a
   corresponding named schema.

Documentation-only change otherwise; no `AGENTS.md` claim is violated. The **Build and test**
section of `AGENTS.md` will be updated, since it currently states that no build or test commands
exist and this task creates the first real ones.

## 11. Risks

| Risk | Mitigation |
|---|---|
| Spec drifts from the PDF silently | one named schema per PDF table, pinned by `x-pdf-section`; §10 step 4 spot-checks the mapping |
| `x-` extensions are invisible in some renderers | all seven extensions also have a prose `description` carrying the same information |
| Repetition between `State` and `Update` schemas rots | the two live adjacent in `schemas/tstat.yaml`; a reviewer sees both at once |
| Bundle output goes stale | `dist/` is regenerated by `npm run bundle`; the README says so |
| Disabled lint rules hide real defects | each disabled rule has an inline justification in `.redocly.yaml`; the safety-critical rules stay on |
