# SYAN / KIOT Smart Switch API (Reverse Engineered)

This repository documents the network protocol used by SYAN Automation
smart switches (InHive Automation LLP), reverse engineered from the
official Android application. SYAN switches are built on a white-labelled
platform referred to internally as "KIOT" (`api.kiot.io`), so most of this
likely applies to other apps built on the same platform under a different
brand.

The goal of this documentation is to let anyone control their own SYAN /
KIOT device directly, over the local network or via the cloud API, without
depending on the official app. **Nothing here requires bypassing authentication. Every endpoint still
requires either your own account login or your own device's per-device
key, both of which only work for devices already registered to your own
account.**

## What this covers

- How the app discovers a device on the local network.
- The local (LAN) HTTP API exposed directly by the device itself, including
  its request-signing scheme.
- The cloud REST API used when the device isn't reachable on the LAN.
- How to obtain the account token and per-device credentials needed to use
  either API.

See [`docs/`](docs/) for the full writeups

## Quick reference

| What                       | Endpoint                                     | Docs                                                      |
| -------------------------- | -------------------------------------------- | --------------------------------------------------------- |
| Login                      | `POST api.kiot.io/user/authenticate_v2`      | [01-authentication.md](docs/01-authentication.md)         |
| Refresh token              | `POST api.kiot.io/api/v1/user/refresh_token` | [01-authentication.md](docs/01-authentication.md)         |
| List homes                 | `GET api/v1/homes/myhomes`                   | [02-device-credentials.md](docs/02-device-credentials.md) |
| List devices + credentials | `GET api/v1/userdevices/mydevices`           | [02-device-credentials.md](docs/02-device-credentials.md) |
| Find device on LAN         | mDNS `_http._tcp`                            | [03-lan-api.md](docs/03-lan-api.md)                       |
| Read relay state (LAN)     | `GET /api/switch` on the device              | [03-lan-api.md](docs/03-lan-api.md)                       |
| Toggle a switch (LAN)      | `POST /api/switch` on the device             | [03-lan-api.md](docs/03-lan-api.md)                       |
| Toggle a switch (cloud)    | `POST api/v1/deviceevents/switch`            | [04-cloud-api.md](docs/04-cloud-api.md)                   |

Start with [01-authentication.md](docs/01-authentication.md) if you're
building something from scratch. Everything else needs a token or a
per-device key obtained through it.

## Status

Confirmed working against a real SW_2_NODE (2-channel) switch module. The
general shape of the protocol (cloud base URL, auth flow, request signing)
is almost certainly shared across SYAN's whole product line, since it's
all the same underlying app and backend; endpoint and field names specific
to other device types are not independently verified here.

## Disclaimer

This is unofficial, independent documentation based on analysis of
publicly distributed client software and traffic to/from a device the
author owns. It is not affiliated with, endorsed by, or derived from any
non-public source belonging to InHive Automation LLP or the SYAN brand.
Use it against your own devices and your own account only.

## License

The original documentation and other original materials in this repository are licensed under the [MIT License](LICENSE). This license does not cover SYAN or KIOT trademarks, the official application, or other third-party materials.
