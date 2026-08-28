---
name: radiomast-api
description: "Use when integrating the Radio Mast REST API at api.radiomast.io/v1: Token authentication, creating radio stations and streams (/v1/radiostations/, /v1/radiostreams/radiomast/, /v1/radiostreams/external/), reading stream status and uptime, the Analytics listener-session time-series/aggregate endpoints, royalty report generation (SoundExchange, ASCAP, BMI, Re:Sound), billing plan slugs, ingest server hostnames, and live Now Playing metadata over Server-Sent Events. Also use when an API call returns 401, when streaming_plan is rejected, or when a listener_capacity_pool must be chosen."
compatibility: "REST/JSON over HTTPS, any language. Verified against www.radiomast.io/docs/api (captured 2026-08-28)."
---

# Radio Mast API

REST API for the Radio Mast platform. JSON responses by default; requests accept
JSON-encoded **or** form-encoded bodies.

**Base URL:** `https://api.radiomast.io/v1`

A browseable HTML interface exists at <https://api.radiomast.io> (log in via
`https://api.radiomast.io/api-auth/login/?next=/v1/`). Use it to discover UUIDs
(especially Listener Capacity Pool UUIDs) and to experiment with Analytics filters.

Coverage today: the **Streaming Network** and **basic Stream Monitoring**.
Alerting and Cloud Transcoders are *not* yet in the API — alert policies and alert
contacts are dashboard-only.

## Authentication

Every request carries an API key in the `Authorization` header, prefixed with the
literal word `Token`:

```
Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b
```

Get the key from the dashboard: **Account → API Keys**
(<https://www.radiomast.io/station/api-keys/>). A missing or bad key yields `401`.

```bash
curl -H "Authorization: Token <your-token>" \
  https://api.radiomast.io/v1/radiostreams/radiomast/
```

List endpoints are paginated and return `{count, next, previous, results}`.

## Resource model

```
Radio Station (organizational parent)
  └── Radio Stream ──── assigned to ──── Listener Capacity Pool (billing/capacity)
        ├── monitoring {} (nested settings)
        └── audio_parameters {} (auto-detected from encoder)
```

Two stream types, on separate endpoints:

| Type | Endpoint | Notes |
| --- | --- | --- |
| Radio Mast stream | `/v1/radiostreams/radiomast/` | Hosted on the Streaming Network, full feature set |
| External stream | `/v1/radiostreams/external/` | Hosted elsewhere; monitoring + transcoder input only |

## Minimum viable flow

**1. Create a station** — `POST /v1/radiostations/`, field `name`. Keep the returned `uuid`.

```bash
curl -X POST -H "Authorization: Token <your-token>" \
  https://api.radiomast.io/v1/radiostations/ -d name="My Radio Station"
# → {"name": "My Radio Station", "uuid": "89fdf652-95a3-4b72-9bf6-6224ab61bd2a"}
```

**2. Create a stream** — `POST /v1/radiostreams/radiomast/`. Required fields:

- `station` — UUID from step 1
- `name` — nickname for the stream
- `listener_capacity_pool` — UUID of the pool whose capacity this stream shares.
  Omitting it falls back to the first pool on the account (backwards compatibility);
  if the account has no pool at all, one is created automatically.

```bash
curl -X POST -H "Authorization: Token <your-token>" \
  https://api.radiomast.io/v1/radiostreams/radiomast/ \
  -d name="MP3 Stream" \
  -d station="b4f98161-6341-4f5e-a677-12a6455c3321" \
  -d listener_capacity_pool="<your-pool-uuid>"
```

**3. Read the credentials off the response** and hand them to an Icecast 2
source-compatible encoder:

| Field | Meaning |
| --- | --- |
| `username` | Source username, typically `source` |
| `password` | Source password |
| `mount` | Mount point. **Some encoders need a leading `/` prepended.** |
| `listening_url` | Public URL to share with listeners (`https://streams.radiomast.io/<uuid>`) |
| `audio_parameters` | `{codec, bitrate, channels, samplerate}` — auto-detected once an encoder connects; before that, defaults derived from the plan |
| `monitoring` | Nested monitoring settings — see `references/streams-and-monitoring.md` |
| `listener_count` | Current live listener count |

The encoder connects to an **ingest server** (not to `streams.radiomast.io`) on
port `8000`. Hostnames and region selection: `references/plans-and-ingest.md`.

> `streaming_plan` is **deprecated** (since 2023-09-20, superseded by Listener
> Capacity Pools). Do not send it. Any value supplied is mapped onto `pooled-1`.

## Where to look next

| Task | Reference |
| --- | --- |
| Stream object fields, monitoring status/uptime, enabling monitoring | `references/streams-and-monitoring.md` |
| Listener session time-series & aggregate queries, royalty reports | `references/analytics.md` |
| Billing plan slugs, ingest server hostnames and regions | `references/plans-and-ingest.md` |
| Live Now Playing metadata via Server-Sent Events | `references/metadata-sse.md` |

Related skills: `radiomast-streaming` (platform features behind these endpoints),
`radiomast-monitoring` (alert policies, which are dashboard-only).

## Billing note

All resources are billed **hourly, minimum one hour**. Creating streams or
transcoders via the API incurs charges immediately.
