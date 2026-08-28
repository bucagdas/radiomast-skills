# Alerting

When a stream has a problem, Alert Contacts are notified according to Alert
Policies. Both are configured from **Alerting** at the top of the Radio Mast
interface.

There is **no API** for either — these are dashboard-only.

## Alert Policies

A policy is a set of rules deciding what triggers an alert and who hears about it.

| Option | Meaning |
| --- | --- |
| **Name** | Nickname for the policy |
| **Apply to** | `All Stations` — applies across the account; or `Choose Stations` — only the selected ones |
| **Alert when** | `any stream is down` — triggers when any stream on the selected stations fails; or `all streams are down` — triggers only when every stream on a station fails |
| **Sensitivity** | Minutes of downtime to tolerate before alerting. Use it to suppress noise from brief blips and alert only on outages long enough to need human intervention. |
| **Contacts** | Who to notify. Integrated Slack channels appear in this list alongside email contacts. |

A default policy is created automatically with a new account.

> The `all streams are down` setting has a side effect on webhooks: when a policy
> is set that way, the `stream` field in the webhook payload is `null`, because no
> single stream identifies the event. See `webhooks.md`.

## Alert Contacts

A contact is a person or a machine to notify.

### Email

Name plus email address. On adding a contact, **a verification email is sent and
the recipient must click the link inside it** to opt in to Radio Mast
notifications. Until then they receive nothing — this is the usual reason a newly
added colleague misses alerts.

### Slack

Radio Mast can message a person or a channel in Slack. Once the Slack integration
is connected, channels appear under Alert Contacts and can be attached to
policies like any other contact.

### PagerDuty

Listed among the supported integrations for alert delivery.

### Webhooks

An HTTP POST to a URL you control, for building custom integrations. Add it the
same way as any other contact, then **remember to attach it to an Alert Policy** —
an unattached webhook never fires. Payload specification: `webhooks.md`.

## Escalation without manual intervention

Multiple policies can apply to the same station, and this is the documented way to
build escalation:

- **Policy A** — sensitivity 0 minutes, contacts: junior staff. Notifies
  immediately on any downtime.
- **Policy B** — sensitivity 120 minutes, contacts: senior staff. Fires only if
  the outage persists past two hours.

Both apply simultaneously, so an outage that resolves quickly only ever reaches
the first tier, while a sustained one escalates on its own.

The same pattern extends to different channels per tier — e.g. Slack for the
first tier, PagerDuty for the second.

## Alerting on shared stations

When a station is shared with a collaborator or team, **those collaborators' own
Alert Policies also apply to the station**. A policy set to "All Stations" will
therefore fire for stations shared *with* you.

To avoid unwanted alerts from someone else's station, set your policy's **Apply
to** to specific stations.

To audit what will fire for a station, open the station and click the **Alerting**
tab in the left sidebar — it lists your policies *and* collaborators' policies
that this station's downtime would trigger.

The alternative approach — one person owning all alerting and adding colleagues
as plain email contacts — keeps configuration centralised and avoids sharing
station access at all. Trade-off: individuals cannot then tune their own
notification rules. See the `radiomast-user-management` skill.
