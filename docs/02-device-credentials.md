# Finding your devices and their per-device credentials

Everything in [`03-lan-api.md`](03-lan-api.md) needs a per-device `apikey`
and `apiSecret`. Both come from the cloud, via your account's device list.

## List your homes

```
GET https://api.kiot.io/api/v1/homes/myhomes?append=wifi_details,prim_user,other_users
Authorization: Bearer <token>
```

Returns a JSON array of homes, each with an `_id` (the "home ID" used
everywhere else below).

## List devices in a home

```
GET https://api.kiot.io/api/v1/userdevices/mydevices?home=<home_id>&append=kiotdevice,swappliance,room
Authorization: Bearer <token>
```

The `append` parameter matters: without it, the response contains only
basic device metadata (name, online status, type) with no credentials or
switch list. With `append=kiotdevice,swappliance,room`, each device
additionally includes a nested `device_info` object and a
`switch_appliances` array.

### Response shape (trimmed to what matters here)

```json
{
  "rooms": [
    {
      "room_name": "Living Room",
      "devices": [
        {
          "kd_id": "<device mac, no colons, lowercase>",
          "device_type": "SW_2_NODE",
          "device_name": "Light",
          "switch_appliances": [
            {
              "_id": "<appliance id>",
              "switch_no": 1,
              "name": "Switch One",
              "current_status": 0,
              "UDid": "<userdevice id>"
            },
            {
              "_id": "<appliance id>",
              "switch_no": 2,
              "name": "Switch Two",
              "current_status": 1,
              "UDid": "<userdevice id>"
            }
          ],
          "device_info": {
            "device_id": "<same as kd_id>",
            "apikey": "<per-device API key, sent on the wire>",
            "apiSecret": "<per-device signing secret, NEVER sent on the wire>",
            "wifi_local_name": "<mDNS instance name, see 03-lan-api.md>",
            "connectivity_type": 1,
            "mqtt_user": "<same as device_id>",
            "mqtt_pass": "<MQTT password, for the push/liveness channel only>"
          }
        }
      ]
    }
  ],
  "other_devices": []
}
```

A device with multiple switch channels (e.g. `SW_2_NODE`, a two-gang
switch) lists one `device_info` for the module as a whole, and one entry
per physical relay in `switch_appliances`, each with its own `switch_no`
and `_id`. The API response does not identify the physical light or
appliance associated with each `switch_no`. Test each switch or check its
label in the SYAN app.

### `apikey` vs `apiSecret`

- `apikey` identifies the device and is sent in the clear as a query
  parameter on every local request.
- `apiSecret` is the shared secret. It is never sent over the network; it
  signs requests locally (see [`03-lan-api.md`](03-lan-api.md)). Treat it
  like a password.

Save both credentials and each `switch_appliances` entry's `_id`,
`switch_no`, and `UDid`. The LAN API needs `apikey`, `apiSecret`, and
`switch_no`. The cloud API also needs the appliance `_id` and `UDid` (see
[`04-cloud-api.md`](04-cloud-api.md)).

## A note on `userdevices/get_ips`

```
GET https://api.kiot.io/api/v1/userdevices/get_ips?home_id=<home_id>
```

Returns a `{ "<wifi_local_name>": "<last known LAN IP>" }` map. This is
a server-side cache of IPs previously resolved by the app via mDNS. Use it
as a fallback only because the address may be stale; the server does not
verify it.
