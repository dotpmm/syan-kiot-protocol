# Authentication

All cloud API calls require a login against the KIOT backend
(`https://api.kiot.io/`), which issues a bearer token.

Almost every authenticated endpoint lives under `/api/v1/`: `https://api.kiot.io/api/v1/<route>`
except for the login endpoint itself, which is hit at the bare root: `https://api.kiot.io/user/authenticate_v2`

A handful of other routes (password reset, registration, OTP flows, and a
couple of others) share this same "no prefix" behavior, but day-to-day use
of the API only needs to know about the login endpoint itself.

## Logging in

```
POST https://api.kiot.io/user/authenticate_v2
Content-Type: application/json

{
  "email": "you@example.com",
  "password": "your-password",
  "loginType": "password",
  "partner": "5e86d5640390c6727b6eb37f"
}
```

The `partner` field is required. `5e86d5640390c6727b6eb37f` is the partner
ID associated with the SYAN-branded app specifically; other apps built on
the same platform will have a different one.

### Response

```json
{
  "token": "<JWT>",
  "refresh_token": "<JWT>",
  "user": { "_id": "...", "email": "...", "homes": ["<home_id>", ...], ... }
}
```

`token` is a JWT. It can be decoded without a key for inspection and
contains your user ID, home IDs, and expiry. Use it as a bearer token on
every subsequent cloud request:

## Refreshing

```
POST https://api.kiot.io/api/v1/user/refresh_token
Content-Type: application/json

{ "refresh_token": "<refresh_token from login>" }
```

Returns a new `token`/`refresh_token` pair in the same shape as login.
