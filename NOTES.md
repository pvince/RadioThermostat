# Local notes

## Running the sniffer

From [references/radiothermostat_cloud/](references/radiothermostat_cloud) (the script imports
`thermocrypto` as a sibling module, so the working directory matters):

```powershell
python.exe .\thermosniff.py -p 8080 88308a948482 e6a28731
```

Arguments are `uuid` then `authkey`; `-p` is the local port. No `-f`, so this is non-forward mode:
the thermostat's POSTs are decrypted and printed, and the reply is `{"ignore":0}`.

Requires `python-dateutil` (`from dateutil import tz`).

Point the thermostat at this machine first, then restore it afterwards:

```powershell
curl -d '{"url":"http://<this-host>:8080"}' http://<thermostat>/cloud
curl -d '{"url":"http://ws.radiothermostat.com/services.svc/StatIn"}' http://<thermostat>/cloud
```
