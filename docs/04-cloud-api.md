# Cloud API

Used when a device isn't reachable on the local network. All requests
need `Authorization: Bearer <token>` from [`01-authentication.md`](01-authentication.md).

## Triggering a switch

```
POST https://api.kiot.io/api/v1/deviceevents/switch
Authorization: Bearer <token>
Content-Type: application/json

{
  "device": "<device_id / kd_id>",
  "userdevice": "<switch_appliances[].UDid>",
  "switch_no": "2",
  "key": 1700000000000,
  "mobId": "98239023",
  "act_type": "switch",
  "id": "<switch_appliances[].  _id>",
  "switch_state": 1
}
```

Field notes:

- `switch_no` is sent as a **string**, even though it's numeric everywhere
  else.
- `key` is `current_unix_time_ms`, a client timestamp. It is not a
  signature like the LAN API's `meta` and `meta1` values.
- `mobId` is the constant `"98239023"` in the official app. Its server-side
  purpose is unknown, but requests use this value.
- `id` is the specific switch appliance's `_id`
  (`switch_appliances[i]._id`), not the device's own `kd_id`/`device_id`.

### Related endpoints (same request shape, different route and payload field)

| Route                                                | `act_type`    | Extra field                                  |
| ---------------------------------------------------- | ------------- | -------------------------------------------- |
| `deviceevents/switch`                                | `switch`      | `switch_state: 0\|1`                         |
| `deviceevents/switch`                                | `regulate`    | `dimm_value: <int>` (dimmer level)           |
| `deviceevents/curtain`                               | `curtain`     | Not specified                                |
| `deviceevents/thermostat`                            | Not specified | Thermostat-specific fields, not covered here |
| `deviceevents/ircustom` / `deviceevents/ircustom_ac` | Not specified | IR-specific fields, not covered here         |

Only the plain on/off switch case (`deviceevents/switch`, `act_type:
"switch"`) has been independently confirmed end-to-end against real
hardware. The others are reconstructed from client code and listed for
completeness, not independently verified.

### Response

```json
{ "status": 1 }
```

`status: 1` indicates success. HTTP `424` means the cloud accepted the
request but could not relay it to the device. This differs from other
4xx/5xx responses, which may indicate a malformed request or another error.

## MQTT: not used for commands

The platform also runs an MQTT broker at `mqtt.kiot.io:8084` (MQTT over
TLS/WebSocket, path `/mqtt`), using each device's `mqtt_user`/`mqtt_pass`
(from `device_info`, see [`02-device-credentials.md`](02-device-credentials.md)).

Based on the app's client code, MQTT is used only for:

- **Liveness pings:** lightweight presence checks published to a
  per-device topic.
- **Inbound push notifications:** state changes published by the device or
  cloud and consumed by the app.

Commands use the HTTPS POST described above, not MQTT publishes. MQTT is
only needed for liveness or live state notifications.

Observed topic names follow `KU/<device_id>/<home_id>/<suffix>`, including
`.../ping/set`, `.../ping/get`, and `.../device/status`. Exact notification
topics and payload formats have not been fully reconstructed.
