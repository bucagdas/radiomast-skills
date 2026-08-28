# Analytics and Royalty Reports

Enhanced daily listener statistics and performing-rights-style reports for
Streaming Network streams. **$10/month per stream.**

**Enable:** Streams → *stream* → **Configuration** tab → under Analytics, click
**Enable Analytics** → **Save Stream**. Data appears within **1–2 hours**.

Data refreshes roughly every **15 minutes**, depending on listener volume.
No tracking cookies are used.

## Listener Sessions tab

A listener session is one connection from a listener to the Streaming Network.
Presented as both a graph and a table.

Filters:

| Control | Purpose |
| --- | --- |
| Stream | All streams, or one specific stream |
| Breakdown by | Country, City, Device, Referrer, or None |
| Filter by | Narrow to one value (e.g. listeners from the United States) |
| Breakdown further | Second-level breakdown applied after filtering (e.g. sessions by city within the US) |

**Graph** — plots the top 5 series. Time resolution: 15 minutes, 1 hour, or 1 day.
Metrics:

- **Active Sessions** — sessions overlapping each interval
- **Uniques** — sessions from unique listeners overlapping each interval; a unique
  listener is a unique (user agent, IP address) pair
- **TLH** — total listener hours contributed to each interval

**Table** — top 10 series plus an aggregate row: active sessions, uniques, average
session duration, and total duration (TLH / ATH). A **Percentages** mode restates
Total Duration and Listener Sessions as shares of their totals — this is how to
get percentage of TLH by country.

## Performances tab

**Play count** = times a track aired. **Performances** = times it was heard. One
airing heard by 10 listeners is 10 performances.

Filterable by individual stream or aggregated across the station. Reported
**monthly**, exportable to CSV. Additional metrics below the table: total
performances, tracks played, tracks per hour for the month.

## Reports

Exported in the style used by performing rights organisations. Some reports have
columns that must be filled in by hand, and some require Extended Metadata from
the encoder.

| Report | Period | Metadata required | Notes |
| --- | --- | --- | --- |
| SoundExchange | Monthly | **Extended**: Artist, Title, Year, Label (or ISRC) | `NAME_OF_SERVICE` and `CHANNEL_OR_PROGRAM_NAME` must be filled in manually. Performances filtered to **US listeners only**, by the fraction of daily US TLH. |
| ASCAP | Quarterly | Basic: Artist, Title | "Service Name" filled in manually. "Number of Performances" = our Play Count. |
| BMI Music Use Report | Quarterly | Basic: Artist, Title | "Performance Count" = our Play Count. |
| Re:Sound | Monthly | **Extended**: Artist, Title, Label | "Number of Plays" = our Play Count. |
| NPR Cadence | Monthly | Basic: Artist, Title | Must be enabled per-stream in Analytics Settings **before** the month you need. Generated on the 1st. |
| Raw Logs | Monthly | — | Listener session HTTP logs, ZIP compressed |

Extended Metadata requires Rocket Broadcaster Pro capturing structured metadata
from automation software — see `extended-metadata.md`.

### CPB → NPR Cadence

With the shutdown of the Corporation for Public Broadcasting, **CPB reports are
discontinued** and replaced by **NPR Cadence**
(<https://cadence.nprstations.org/>). Past CPB reports remain downloadable until
**2026-10-01**.

NPR Cadence and Raw Logs both share a trap: they are generated on the **1st of
each month** and only cover months *after* the setting was enabled. Turn them on
before you need them — they cannot be backfilled.

Billing for both is charged in full on the 1st of each month when reports
generate, reflecting archival and long-term retention costs.

### PPL

There is no PPL-style report, but the inputs are available:

- **Listener Sessions tab** — percentage of listener hours by country (Percentages
  tab); TLH per month or quarter (clear Breakdown and Filter, set the period)
- **Performances tab** — average tracks webcast per hour

## Bots and filtering

Known bot traffic is classified into a Device category called **Bot**, visible in
the Listener Sessions tab. Radio Mast Stream Monitoring traffic is filtered out
of all Analytics statistics entirely.

## Custom referrers

Override the Referrer per URL to attribute traffic to a source — one URL per app,
per site, per campaign. Append `referer=value` to the stream URL:

```
https://streams.radiomast.io/mymount?referer=TuneIn
```

**Spelled `referer`, with a single "r"**, following the HTTP header's historical
misspelling. Those listeners then show up under that referrer in Analytics.

## Settings tab

| Setting | Effect |
| --- | --- |
| Minimum Listener Session Duration | Sessions shorter than this are excluded from Listener Sessions data. Default **5 seconds**. Does not affect performance reports, except SoundExchange. |
| Exclude Bots | Pre-filters and discards known bot sessions. Recommended. |
| Analytics / Raw Log Archiving / NPR Cadence | Toggled individually per stream |

## FAQ points worth knowing

- **"Unknown"** in the table means geolocation partially failed — e.g. country
  resolved but city did not.
- **Timezone** is the viewing user's local timezone, set in the User Profile. For
  a station shared with you, data displays in the **station owner's** timezone.
- **TLH by country** is available via the Listener Sessions breakdown.

## Programmatic access

The same listener-session data and report generation are available through the
API — see the `radiomast-api` skill, `references/analytics.md`.
