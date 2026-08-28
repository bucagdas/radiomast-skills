---
name: radiomast-monitoring
description: "Use when working with Radio Mast Stream Monitoring: monitoring Icecast, Shoutcast, RSAS or any HTTP/ICY radio stream for uptime and silence, configuring Alert Policies and Alert Contacts, escalation rules, Slack and PagerDuty integration, alert webhook payloads, silence detector thresholds and duration, uptime measurement criteria, and filtering Radio Mast's own monitoring traffic out of listener statistics. Also use when a stream shows as down, when silence alerts fire too often or not at all, or when monitoring bots pollute listener reports."
compatibility: "Works with any HTTP or ICY stream: Icecast 2.3/2.4, Icecast-KH, Shoutcast 1.9.8/2, RSAS, AIS. Verified against www.radiomast.io/docs/stream-monitoring (captured 2026-08-28)."
---

# Radio Mast Stream Monitoring

Measures the uptime of internet radio streams and alerts when they go down or go
silent. Works against **any** Icecast or Shoutcast stream — the stream does not
have to be hosted on Radio Mast.

Typical uses: alerting station staff when a broadcast drops off air, and
independently verifying that a streaming provider is meeting its SLA.

## What "up" means

A stream is considered up when **both** criteria hold:

1. **New listeners can connect to the stream.**
2. **No more than 10 consecutive seconds of silence** is heard. *(Optional —
   only when silence detection is enabled.)*

Uptime is the percentage of time those criteria are satisfied.

**Resolution limit:** streams are checked **once per minute**, so uptime is
accurate to 1 minute and **outages shorter than a minute may go undetected.**
This is the single most important caveat when reconciling Radio Mast's numbers
against another source.

When a check fails, a "down" event is created and alerts go out according to the
configured Alert Policies.

## Capabilities

- 1-minute check interval and accuracy
- Email, Slack, PagerDuty, and custom webhook alerting
- 24-hour, 7-day, and 30-day cumulative uptime figures
- Alert Policies with adjustable sensitivity — how much downtime to tolerate
  before alerting
- Multiple policies combine to give **automatic escalation** without manual
  intervention
- Silence detection, with recordings of detected silence archived for playback
- Failed checks include diagnostic detail on what went wrong
- Event history covering up to **3 previous months**

## Compatibility

Any streaming server serving HTTP or ICY streams. Explicitly tested with:

- Rocket Streaming Audio Server (RSAS)
- Icecast 2.3 and 2.4
- Icecast-KH
- Shoutcast 2
- Shoutcast 1.9.8
- AIS

## Getting started

**Monitor a stream:** sign in → "Add existing radio station" → paste the **Stream
URL** (the listener-facing link from your host; must be Icecast 2 or SHOUTcast) →
name the station. Radio Mast detects stream details and starts monitoring
automatically, including silence if the plan covers it.

History lives under **Streams → *stream* → Monitoring** tab.

**Configure alerting:** click **Alerting** at the top of the interface. A default
Alert Policy is created automatically; click its name to customise it.

**Add a contact:** Alerting → **Add Contact** → name and email → **Save Contact**.
A verification email is sent and **the recipient must click the link to opt in**
before they can receive alerts. Then attach the contact to a policy and save.

## Reference map

| Topic | Reference |
| --- | --- |
| Alert Policies, contacts, Slack, escalation patterns | `references/alerting.md` |
| Webhook alert HTTP payload specification | `references/webhooks.md` |
| HTTP/ping/silence test internals, thresholds, monitoring IPs and user agents | `references/tests-and-technical-details.md` |

Related skills: `radiomast-api` (reading `monitoring.status` and uptime
programmatically — note that **alerting itself has no API**),
`radiomast-streaming` (backup streams and the hosting-side SLA),
`radiomast-user-management` (how collaborators' own alert policies apply to a
shared station).

## Things that commonly surprise people

- **Alert Policies and Alert Contacts are dashboard-only.** There is no API for
  them; the API exposes monitoring status and uptime but cannot configure alerts.
- **Silence detection does not work on streams using Custom Listener
  Authentication** — the monitor cannot authenticate. There is a token-based
  workaround in the `radiomast-streaming` skill.
- **Monitoring connections appear as listeners** in a streaming provider's logs.
  Filter them out of statistics and royalty reports — see
  `references/tests-and-technical-details.md`. On Radio Mast's own Analytics this
  filtering is already done automatically.
- **Backup Stream failover does not trigger on silence**, only on encoder
  disconnect. Silence detection is what covers the silent-but-connected case.
