# Streaming Network SLA

Applies to customers on **paid** Streaming Network plans.

## The guarantee

- **Service Level Objective: 99.99% monthly uptime.**
- Missing it entitles the customer to request a **Service Credit** applicable to
  future bills.

## How uptime is measured

The Streaming Network counts as **available** if **new listeners can connect to
the stream**. Radio Mast measures service uptime, error rate, ping time, and
connectivity through server monitoring.

**Downtime** is the total minutes in a month across all Downtime Periods.

**A Downtime Period is a continuous outage longer than 60 seconds.** Intermittent
interruptions shorter than 60 consecutive seconds do not count toward any
Downtime Period.

```
monthly uptime % = (total minutes in month − downtime minutes) / total minutes in month
```

## Requesting a service credit

- Credit is **2×** the amount paid during the period the service was down.
- Notify Radio Mast Support **within 30 days** of the downtime.
- Provide **log files** showing the Downtime Periods with dates and times.
- Credits are capped at **50% of the monthly bill**.
- Credits cannot be exchanged for cash or transferred; they are drawn down
  against the next bill.

The log file requirement is the practical catch — a broadcaster wanting to be
able to claim needs its own independent record of outages. Stream Monitoring's
event history (up to 3 months) is the natural source; see the
`radiomast-monitoring` skill.

## Scheduled downtime

Notified **at least 48 hours in advance**, and capped at **8 hours per calendar
year**. Scheduled downtime does not count against the SLO.

## Exclusions

Not counted as downtime:

- Slowness establishing connections
- Delays in statistics processing
- Problems outside the Radio Mast network, e.g. between your ISP and their servers
- Encoder issues, including your encoder disconnecting
- Scheduled downtime

Also excluded from the SLA:

- Issues from factors outside Radio Mast's reasonable control
- Issues caused by customer or third-party software or hardware
- Issues from reaching or exceeding plan limits, or account suspension/termination
- Issues from abuse or Terms of Service violations
- Issues from action or inaction by the customer or a third party

Note the practical consequence: **encoder disconnects are excluded**, so
broadcaster-side connectivity failures are not claimable. Mitigating those is
what Backup Streams and redundant ingest are for — see `backup-streams.md`.
