# Stream Objects and Monitoring via the API

## Full stream object

`GET /v1/radiostreams/radiomast/<uuid>/` (or `/v1/radiostreams/external/<uuid>/`)

```json
{
  "uuid": "355ab84d-d2b2-4dd5-90f2-372befc49547",
  "station": "b4f98161-6341-4f5e-a677-12a6455c3321",
  "name": "MP3 Stream",
  "username": "source",
  "password": "<snipped>",
  "mount": "355ab84d-d2b2-4dd5-90f2-372befc49547",
  "listening_url": "https://streams.radiomast.io/355ab84d-d2b2-4dd5-90f2-372befc49547",
  "streaming_plan": "pooled-1",
  "analytics_plan": null,
  "listener_capacity_pool": "7316cd82-2daf-4a06-9851-47d498406c26",
  "audio_parameters": {
    "codec": "MP3",
    "bitrate": 128,
    "channels": 2,
    "samplerate": 44100
  },
  "monitoring": {
    "plan": "silence_detection",
    "enabled": true,
    "silence_detection": true,
    "status": "OK",
    "uptime_24_hours": "100.00%",
    "uptime_7_days": "99.99%",
    "uptime_30_days": "99.95%",
    "last_tested_at": 1580941676,
    "silence_threshold_db": -60,
    "silence_duration": 15
  },
  "listener_count": 5
}
```

Both stream types (`radiomast` and `external`) expose the identical `monitoring`
dictionary.

## Enabling monitoring

Monitoring is toggled by writing the **nested** `monitoring.plan` field. There is
no separate "enable" boolean to set — `enabled` and `silence_detection` are
derived read-only consequences of the plan.

| `monitoring.plan` | Effect |
| --- | --- |
| `"basic"` | Uptime monitoring only |
| `"silence_detection"` | Uptime monitoring **and** silence detection |
| `null` | Monitoring disabled |

## Monitoring field reference

| Field | R/W | Meaning |
| --- | --- | --- |
| `plan` | **write** | Billing plan slug; the switch that enables/disables monitoring |
| `enabled` | read-only | True when basic uptime monitoring is on |
| `silence_detection` | read-only | True when the plan includes silence detection |
| `status` | read-only | `OK` / `Failed` / `Pending` / `Disabled` — see below |
| `uptime_24_hours` | read-only | 24-hour uptime percentage, as a string |
| `uptime_7_days` | read-only | 7-day uptime percentage |
| `uptime_30_days` | read-only | 30-day uptime percentage |
| `last_tested_at` | read-only | UNIX timestamp of the last check |
| `silence_threshold_db` | **write** | RMS dB threshold under which audio counts as silent |
| `silence_duration` | **write** | Seconds below the threshold before the stream is judged silent |

### `status` values

| Value | Meaning |
| --- | --- |
| `OK` | Stream is online. If silence detection is on, it is also audible. |
| `Failed` | Stream is down. |
| `Pending` | Monitoring is on but no result yet — normally only the first ~60 seconds. |
| `Disabled` | Monitoring is not enabled on this stream. |

Uptime percentages read `"N/A"` before any check has completed.

### Silence detector values

The API object reports `silence_threshold_db: -60` / `silence_duration: 15` as
stream defaults. The Stream Monitoring docs describe the detector's own baseline
as −40 dB RMS with 10 consecutive silent seconds sampled from up to 15 seconds
per minute. Treat the values on the stream object as authoritative for a given
stream and read them back after writing.

Dashboard-configurable ranges: threshold −20 to −60 dB, duration 5 to 30 seconds.

## Alerting is not in the API

Alert Policies and Alert Contacts are configurable **only** from the dashboard at
<https://www.radiomast.io/alerting/>. There is no API surface for them. Reading
`monitoring.status` on a schedule is the API-side substitute; for push delivery,
configure a webhook Alert Contact in the dashboard instead
(see the `radiomast-monitoring` skill).

## Monitoring an authenticated stream

If a stream uses Custom Listener Authentication, monitoring can still verify
uptime but **cannot** do silence detection — the monitor does not know the
auth parameters. Workaround: have the auth backend accept a dedicated monitoring
token and point monitoring at a URL carrying it, e.g.
`https://streams.radiomast.io/example?internal_monitoring=secretpassword`.
