# Monitoring Tests and Technical Details

Radio Mast runs several distinct tests against a stream. Failed checks include
diagnostic detail, so knowing which test failed narrows the cause considerably.

## HTTP test (streaming server and encoder)

Connects to the stream exactly as a new listener would. **If this passes,
listeners can connect.**

Pass condition: HTTP response code **200 or 301**. For Shoutcast 1.x servers, ICY
response headers are also accepted.

Causes of failure:

| Cause | Signature |
| --- | --- |
| No encoder connected to the mount | HTTP 404 |
| Mount misconfigured or missing from the server config | HTTP 404 / error |
| **Stream exceeded its listener capacity** | Server returns an HTTP error because the cap is hit |
| Streaming server down | Software not running, or not reachable from the internet |

The capacity case is worth calling out: a stream can be "down" by this test purely
because it is **too popular**. On Radio Mast hosting, that maps to a Listener
Capacity Pool at capacity with the overage policy set to deny new listeners.

## Ping test

Runs **only when the HTTP test has failed**, as follow-up diagnosis. Pings the
streaming server to determine whether the whole host is unreachable.

A failed ping suggests:

- The streaming server's internet connection is down
- The server machine is powered off
- A network issue has made it unreachable

So: HTTP fails + ping **passes** → the server is alive, the problem is the stream
or mount. HTTP fails + ping **fails** → the whole host or its connectivity is gone.

## Silence detector

Detects accidental broadcasts of silence. Runs **once per minute** and is designed
for prolonged silence, not momentary dips.

**Documented defaults:**

- Threshold: **−40 dB RMS** (about 1% of linear PCM signal)
- Sampling: audio monitored for up to **15 seconds per minute**
- Trigger: **10 consecutive seconds** below the threshold

Recordings of detected silence are **archived and playable** from the stream's
**Monitoring** tab — useful for confirming a real fault versus a quiet passage.

### Adjustable threshold and duration

Configurable per stream from the **Configuration** tab:

| Setting | Range |
| --- | --- |
| Silence Threshold | −20 to −60 dB |
| Silence Duration | 5 to 30 seconds |

Lower (more negative) thresholds are more permissive — quiet audio is less likely
to be judged silent. Longer durations require silence to persist before failing.

> The API's stream object reports per-stream defaults of
> `silence_threshold_db: -60` and `silence_duration: 15`, which differ from the
> −40 dB / 10 s figures the monitoring docs give for the detector itself. Read the
> values back off the stream object for a definitive answer for a given stream.

### Tuning for noisy alerts

Two distinct levers, applied at different layers:

1. **Detector level** (Configuration tab) — change what counts as silence at all.
2. **Alert level** (Alert Policy sensitivity) — keep the detection but defer the
   alert until silence has persisted, e.g. 10 minutes.

The docs recommend the second for deferring alerts on longer silences, leaving
the detector's own sensitivity intact so the event history stays accurate.

## Filtering Radio Mast out of your own reports

Radio Mast's monitoring connections show up as **listener sessions** in a
streaming provider's logs. Left in, they inflate listener statistics and royalty
reports.

*(On Radio Mast's own Analytics this is already handled — monitoring traffic is
filtered out of all statistics automatically. This section matters for
third-party-hosted streams.)*

### By user agent (recommended)

Monitoring requests always carry one of:

```
RocketMonitorBot/1.0 (+https://www.radiomast.io)
rocketmonitor 1.0
```

Filter any session whose user agent starts with `RocketMonitorBot` or
`rocketmonitor`.

### By IP address

Alternatively, exclude the monitoring network:

```
206.189.213.180
45.32.95.56
149.248.5.19
74.119.150.162
74.119.150.198
51.222.141.97
158.69.49.250
207.174.104.82
```

**This list is subject to change** — last updated 2026-06-24 in the docs.
Prefer user-agent filtering, which does not go stale.

## Streams behind custom authentication

Basic uptime monitoring works, but **silence detection does not** — the monitor
has no way to supply the authentication parameters. The workaround is a dedicated
monitoring token accepted by the auth webhook, with monitoring pointed at a URL
carrying it. See the `radiomast-streaming` skill,
`references/custom-listener-authentication.md`.
