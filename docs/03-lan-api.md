# LAN API

Devices expose a plain HTTP (no TLS) API directly, on port 80, on whatever
local network they're connected to. This works with zero dependency on the
cloud once you have the per-device `apikey`/`apiSecret`
(see [`02-device-credentials.md`](02-device-credentials.md)).

## Finding the device on your network

Devices advertise themselves over mDNS as an `_http._tcp` service. The
instance name matches the `wifi_local_name` field from the device's
`device_info` (minus the trailing `.local`), and empirically follows the
pattern `<device_type_lowercase>_<mac_no_colons>`, e.g.
`sw_2_node_<mac>` for an `SW_2_NODE` module.

Any standard mDNS browser/resolver works:

```
dns-sd -B _http._tcp local.          # macOS
avahi-browse -r _http._tcp           # Linux
```

or resolve the known instance name directly to an A record with an
mDNS/DNS-SD library, such as ESP-IDF's `mdns_query_a`, or by using
`ping <instance>.local` on desktop operating systems.

The resolved IP can change because it is assigned by DHCP. Re-resolve the
instance name if a request starts failing.

## Request signing

Every LAN request needs two extra query parameters, `meta` and `meta1`,
computed like this:

```
meta1 = str(current_unix_time_ms)[2:11]      # middle 9 digits of the 13-digit epoch-ms value
meta  = hex(HMAC_SHA256(key = apiSecret, message = f"{meta1},{apikey}"))
```

Append both to the URL: `...&meta=<meta>&meta1=<meta1>`.

`apikey` is sent as a query parameter and identifies the device. It is not
secret. `apiSecret` secures the request and is never transmitted.

**On `meta1`'s value:** despite looking like a timestamp, what actually
matters is that each successive value sent to a given device is _strictly
greater_ than every value it has ever accepted before. The device appears
to remember the highest `meta1` it has seen (anti-replay) and rejects
anything not strictly greater than that, returning `403 UNAUTHORIZED`.
This means:

- A client with an accurate real clock, sending genuine epoch-ms-derived
  values, works correctly by construction (time only moves forward).
- A client without access to real time (e.g. an embedded device with no
  RTC/NTP and no internet) must instead maintain its own persistent,
  monotonically increasing counter across restarts, seeded high enough to
  exceed any value the device might already have seen. A boot-relative
  counter that resets to a small number on every reboot will eventually
  send a smaller value than one already accepted, and get silently
  rejected from then on until a value exceeding the device's memory is
  sent again.

## `GET /api/switch`: read relay states

```
GET http://<device-ip>/api/switch?apikey=<apikey>&meta=<meta>&meta1=<meta1>
Content-Type: application/x-www-form-urlencoded
```

The `Content-Type` header is required even for this bodyless GET. Omitting
it returns `403 UNAUTHORIZED`, regardless of whether the signature is
valid.

### Response

```json
{ "relays": [false, true] }
```

One boolean per physical switch channel, in `switch_no` order (index 0 =
`switch_no` 1, and so on).

## `POST /api/switch`: toggle a relay

```
POST http://<device-ip>/api/switch?apikey=<apikey>&meta=<meta>&meta1=<meta1>
Content-Type: application/x-www-form-urlencoded

key=<switch_no>&value=<0|1>
```

`key` is the 1-indexed `switch_no` you want to control, `value` is `0`
(off) or `1` (on). A successful response also returns the updated
`{"relays": [...]}` array.

## Timeouts

The app uses a 15 second timeout for LAN calls. This appears to be a
client-side setting, not a server requirement.
