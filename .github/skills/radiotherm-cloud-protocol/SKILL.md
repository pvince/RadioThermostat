---
name: radiotherm-cloud-protocol
description: 'Reference for the Radio Thermostat CT80 cloud protocol — the encrypted push channel the thermostat uses to POST state to a backend. Use when implementing, debugging, or extending cloud communication: message framing, AES/HMAC key derivation, the main_header/tstat/diagnostics payload, cloud_request commands, eventlog and datalog history, or when writing a mock cloud server for tests.'
---

# Radio Thermostat CT80 Cloud Protocol

The thermostat runs a client that POSTs to a configured cloud URL on an interval. This skill
documents that protocol as recovered from the device and from firmware analysis.

**Provenance:** the crypto and message shapes below are based on the prior-art project
[pvince/radiothermostat_cloud](https://github.com/pvince/radiothermostat_cloud), a fork of
[ceesb/radiothermostat_cloud](https://github.com/ceesb/radiothermostat_cloud), which reverse
engineered a CT-50 V1.94 firmware image and captured live traffic. The CT80 shares this protocol.
Treat every claim here as *observed*, not *specified* — the vendor never published it.

As this investigation produces evidence-backed findings about cloud interactions, consider adding
the supporting details to the fork so they are available alongside its crypto, sniffer, and
captures. Cite the capture, firmware analysis, or other source for each finding; keep unverified
observations explicitly marked as such.

## Where the configuration lives

The thermostat exposes its own cloud settings through the **local** REST API. This is how you
discover the credentials and how you redirect the device to your own server.

```bash
# Credentials and current target
curl http://<thermostat>/cloud
```

```json
{
  "interval": 300,
  "url": "http://ws.radiothermostat.com/services.svc/StatIn",
  "status": 1,
  "enabled": 1,
  "authkey": "11223344",
  "status_code": 200
}
```

```bash
# Device identity — the uuid is the other half of the key material
curl http://<thermostat>/sys
```

```json
{ "uuid": "cee5bdefaced", "api_version": 113, "fw_version": "1.04.84", "wlan_fw_version": "v10.105576" }
```

To point the device at a local server, POST to `/cloud`:

```bash
curl -d '{"url":"http://192.168.0.10:8080"}' http://<thermostat>/cloud
curl -d '{"enabled": 0}' http://<thermostat>/cloud   # stop posting
curl -d '{"enabled": 1}' http://<thermostat>/cloud   # resume posting
```

Note the PDF lists `/cloud/url` and `/cloud/authkey` as **deprecated** — the live device uses the
composite `/cloud` resource shown above.

## Message framing

Every exchange is a JSON header concatenated with a binary ciphertext body. There is no separator;
the header ends at the first `}`.

```
{"uuid":"<uuid>","format_ver":"<ver>","eiv":"<hex iv>"}<ciphertext bytes>
```

- `eiv` — the 16-byte AES-CBC IV, hex encoded. The thermostat generates a fresh IV per POST.
- The **server replies using the same IV**.
- The ciphertext is `AES-128-CBC( HMAC-MD5(authkey, msg) || msg )`, zero-padded to a 16-byte multiple.

## Key derivation

Two keys, both derived from the `authkey`; the AES key also mixes in the `uuid`.

```python
def uuid2salt(uuid: bytes) -> bytes:
    # last 8 bytes of the uuid
    return uuid if len(uuid) == 8 else uuid[-8:]

def gen_aeskey(uuid: bytes, authkey: bytes, loops: int = 1000) -> bytes:
    salt = uuid2salt(uuid) + b"\x00\x00\x00\x01"
    ret = hmac_sha1(authkey, salt)
    data = ret
    for _ in range(1, loops):
        data = hmac_sha1(authkey, data)
        ret = bytes(a ^ b for a, b in zip(ret, data))
    return ret[0:16]

def gen_hashkey(authkey: bytes) -> bytes:
    return md5(authkey[0:8]).digest()[0:16]
```

`gen_aeskey` is PBKDF2-shaped but **not** PBKDF2 — it XOR-accumulates HMAC-SHA1 rounds. Do not
substitute `hashlib.pbkdf2_hmac`; the output will not match.

The `authkey` is nominally 8 characters but the server only ever issued hex strings, so the real
secret is 32 bits. Keys are stable until the device is re-provisioned.

## Payload: thermostat → server

A normal heartbeat carries current state:

```json
{
  "main_header": {
    "uuid": "cee5bdefaced", "api_version": 113, "fw_version": "1.04.84",
    "epoch": 23, "sequence": 8949
  },
  "diagnostics": {},
  "tstat": {
    "temp": 67.50, "tmode": 1, "fmode": 0, "override": 1, "hold": 0,
    "t_heat": 66.50, "tstate": 0, "fstate": 0,
    "time": { "day": 6, "hour": 13, "minute": 20 },
    "t_type_post": 0
  }
}
```

- `sequence` increments per POST — use it to detect gaps and duplicates.
- `epoch` is a session/connection counter, not a timestamp.
- `tstat` mirrors the local `/tstat` resource, so field semantics come from the PDF.
- `diagnostics` is an empty object on a plain heartbeat.

When the server has asked for something, the next POST carries it instead of (or alongside) the
heartbeat, and includes `"cloud_request": 1`:

```json
{
  "main_header": { "...": "..." },
  "cloud_request": 1,
  "program": {
    "heat": {
      "0": [390, 62.50, 1200, 61, 1200, 61, 1200, 61],
      "5": [540, 62.50, 1320, 61, 1320, 61, 1320, 61]
    }
  }
}
```

The `program` shape is identical to the local `/tstat/program/<mode>` resource: keys `0`–`6` are
Mon–Sun, values are flat `[minute, setpoint, minute, setpoint, ...]` pairs.

## Payload: server → thermostat

The server replies with a command object. `{"ignore": 0}` means "nothing to do, acknowledged".

```json
{"ignore": 0}
{"t_heat": 70.0}
{"cloud_request": {"eventlog": 1}}
```

Full observed command set:

```
{"command":"reboot"}
{"wd_timeout":"INTEGER"}
{"wd_strobe":"INTEGER"}
{"upgrade":{"fs_url":"STRING","fw_url":"STRING"}}
{"cloud":{"interval":"INTEGER","url":"STRING"}}
{"cloud_request":{"sys":{"wd_timeout":1}}}
{"cloud_request":{"sys":{"rssi":1}}}
{"cloud_request":{"sys":{"diag_live":1}}}
{"cloud_request":{"sys":{"diag_history":1}}}
{"cloud_request":{"power":1}}
{"cloud_request":{"model":1}}
{"cloud_request":{"datalog":1}}
{"cloud_request":{"eventlog":1}}
{"cloud_request":{"humidity":1}}
{"cloud_request":{"thumidity":1}}
{"cloud_request":{"stage_delay":1}}
{"cloud_request":{"fan_ctime":1}}
{"cloud_request":{"lock_mode":1}}
{"cloud_request":{"save_energy":1}}
{"cloud_request":{"hvac_rec_mode":1}}
```

`cloud_request` is a **pull**: the server asks, the thermostat answers in its *next* POST (typically
seconds later, not on the next interval). Design any server as a state machine that remembers
outstanding requests keyed by `uuid`.

## History data

This is the part that matters for the "view historic data" goal.

**eventlog** — roughly the last 30 minutes, one row per ~5 minutes:

```json
{
  "cloud_request": 1,
  "eventlog": [
    ["hour","minute","relay","temp","humidity","ttemp"],
    [13,9,64,67.00,0,66],
    [13,15,64,67.00,0,66],
    [13,40,65,67.50,0,70]
  ]
}
```

The first row is a **header naming the columns** — parse it, do not assume fixed positions.
`relay` is a bitfield of active HVAC relays (heat/AC/fan stages), which is what makes runtime
accounting possible. `ttemp` is the target at that sample.

**datalog** — requested with `{"cloud_request":{"datalog":1}}`; longer-horizon history than
eventlog. The exact column set was not captured in the prior art — verify against a live device
before relying on it.

## Implementation notes

- **Padding is zero bytes, not PKCS#7.** Strip trailing `\x00` after decrypting.
- **Verify the MAC before parsing.** The first 16 plaintext bytes are the HMAC-MD5; compare with
  `hmac.compare_digest`.
- **The reply reuses the request IV.** Do not generate a new one.
- **`Content-Length` is required** — the device does not support chunked encoding.
- **The device's own web server is single-threaded.** If you also poll the local API while running
  a mock cloud server, serialize your calls.
- **`-1` means invalid.** Any `tstat` field equal to `-1` indicates a failed read.

## Testing without a device

Run a local HTTP server, point the thermostat at it with `POST /cloud`, and respond with
`{"ignore": 0}`. This exercises the real crypto path end to end. For unit tests, capture a
request/response pair once and replay it — the crypto is deterministic given `uuid`, `authkey`,
and `eiv`.

## Open questions

Record answers here as they are confirmed, with the evidence:

- [ ] `datalog` column layout and retention window
- [ ] Whether `epoch` resets on reboot or on re-provision
- [ ] Full `diagnostics` schema (`diag_live` / `diag_history` responses)
- [ ] Schedule write path — does the server push `program` back, or only read it?
- [ ] Behavior when the server returns a non-200 or malformed body
