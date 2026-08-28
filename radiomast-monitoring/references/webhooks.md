# Alert Webhooks

Radio Mast POSTs to a URL of your choice when a stream goes down **and again when
it comes back up**, for building custom integrations.

**Setup:** <https://www.radiomast.io/alerting/> → **Add Contact** → add the
webhook. Then **attach it to an Alert Policy** — a webhook contact that is not on
a policy never fires.

## Request

- Method: **HTTP POST**
- Body: **JSON-encoded**

Respond with **`HTTP 200 OK`**.

### Body fields

| Field | Meaning |
| --- | --- |
| `timestamp` | UNIX timestamp (UTC) of when the event was created |
| `summary` | Plain-text description of the event |
| `event` | Object, described below |

`event`:

| Field | Meaning |
| --- | --- |
| `type` | `down` when the stream is down, `up` when it recovers |
| `stream` | Object — **optional, may be `null`**, see below |
| `station` | Object with `id` (station UUID) and `name` |

`event.stream` (when present):

| Field | Meaning |
| --- | --- |
| `id` | Stream UUID |
| `name` | Stream name |
| `listening_url` | The stream URL that was monitored |
| `silence` | Boolean — whether silence was detected. **Only present when silence detection is enabled on this stream.** |

### The null-stream case

If the triggering Alert Policy is set to notify only when **all streams are
down**, `event.stream` is **`null`** — the event describes the station as a whole,
not one stream.

Handlers must tolerate this. Reading `event.stream.id` unconditionally will throw
for exactly the policies that signal the most serious outages.

## Example payload

```json
{
  "timestamp": 1579728021,
  "summary": "Example FM Alert: Stream 1 is down",
  "event": {
    "type": "down",
    "stream": {
      "id": "6ffd5f90-64dd-421d-b48a-349eee8ca535",
      "name": "Stream 1",
      "listening_url": "http://yourstreamexample.com/mount",
      "silence": true
    },
    "station": {
      "id": "fd75e020-9569-4e9a-af3f-a8e1ea9c87d3",
      "name": "Example FM"
    }
  }
}
```

## Handler notes

- Expect **paired events**: a `down` followed later by an `up` for the same
  stream. Correlate on `event.stream.id`, falling back to `event.station.id` when
  `stream` is null.
- `silence: true` distinguishes "connected but silent" from "unreachable" — worth
  routing differently, since the remedies differ (check the audio chain vs. check
  the encoder/server).
- Sensitivity settings on the policy mean the `timestamp` is when the **alert**
  was created, which can be well after the outage began.

## Not to be confused with

This is the **outbound alert** webhook. Radio Mast has a second, unrelated webhook
— **Custom Listener Authentication**, an inbound request that authorises listeners
on Streaming Network streams. That one is form-encoded, not JSON, and lives in the
`radiomast-streaming` skill.
