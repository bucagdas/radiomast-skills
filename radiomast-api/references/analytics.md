# Analytics API

Daily aggregated listener-session statistics for Streaming Network streams that
have **Analytics enabled** ($10/month per stream). Data can be filtered by
country, city, or player across a date range, and returned either as a daily
time series or as a single aggregate per series.

Three endpoints:

| Endpoint | Purpose |
| --- | --- |
| `/v1/analytics/listener-sessions/time-series` | One datapoint per day per series — suitable for graphs |
| `/v1/analytics/listener-sessions/aggregate` | One datapoint per series over the whole range — suitable for tables |
| `/v1/analytics/reports` | Asynchronous royalty/performance report generation |

## Listener session queries

Method: `GET`. Both listener-session endpoints take the identical parameter set.

| Parameter | Meaning |
| --- | --- |
| `station` | Station UUID to filter by. Aggregated across all stations if `null`. |
| `stream` | Stream UUID to filter by. Aggregated across all streams if `null`. |
| `timestamp_after` | Start of range, `YYYY-MM-DD` (e.g. `2021-05-01`) |
| `timestamp_before` | End of range, `YYYY-MM-DD` (e.g. `2021-05-31`) |
| `breakdown_dimension` | `Country`, `City`, or `Player` |
| `breakdown_filter_by_value` | Single value to filter the breakdown to. `Country` takes ISO 3166-1 alpha-2 codes (`US`). For `City`/`Player`, discover valid values in the Analytics web UI. Omit or `null` to get a row per value of the dimension. |
| `breakdown2_dimension` | Second-level drilldown. Requires both `breakdown_dimension` **and** `breakdown_filter_by_value` to be set. |
| `breakdown2_filter_by_value` | Filter applied to the second-level breakdown. |

Filtering is what controls how many series come back. Specify
`breakdown_dimension` + `breakdown_filter_by_value` to get a single series;
leave the filter off to get one series per dimension value (e.g. per country).

### Example — US listeners, May 2021, aggregated

```bash
curl -X GET -H "Authorization: Token <your-token>" \
  https://api.radiomast.io/v1/analytics/listener-sessions/aggregate \
  -d station="26dcdabf-9217-4a5d-9722-037da269fdc1" \
  -d stream="6073c473-7930-4718-a174-ae03e6ea9550" \
  -d timestamp_after="2021-05-01" \
  -d timestamp_before="2021-05-31" \
  -d breakdown_dimension="Country" \
  -d breakdown_filter_by_value="US" \
  -d breakdown2_dimension="null"
```

```json
{
  "count": 1,
  "next": null, "previous": null,
  "results": [{
    "breakdown_dimension": "Country",
    "breakdown_filter_by_value": "US",
    "breakdown2_dimension": null,
    "breakdown2_filter_by_value": null,
    "listener_sessions": 228,
    "session_duration_avg": 1782,
    "session_duration_total": 407090
  }]
}
```

### Result metrics

| Field | Meaning |
| --- | --- |
| `listener_sessions` | Number of individual listener connections |
| `session_duration_avg` | Mean session duration in **seconds**. Not available for the "Other" aggregation — returns zero there. |
| `session_duration_total` | Sum of all session durations in **seconds**. Divide by 3600 for TLH / ATH (total listener hours / aggregate tuning hours). |

Setting both `breakdown_dimension` and `breakdown_filter_by_value` explicitly to
`null` on the aggregate endpoint returns plain totals for the station or stream.

## Reports API

`/v1/analytics/reports` — methods `POST` and `GET`.

**This API is asynchronous.** `POST` queues a report; poll with `GET` until
`status` becomes `success`, then fetch `download_url`.

| Parameter | Meaning |
| --- | --- |
| `station` | **Required.** Station UUID. |
| `stream` | Stream UUID. Aggregated across all streams if `null`. |
| `report_type` | `ascap`, `bmi_musicusereport`, `soundexchange`, `resound`, `cpb` |
| `year` | Year of the reporting period |
| `month_or_quarter` | `q1`–`q4` for quarterly types; `1`–`12` for monthly types |

Period per type:

- **Quarterly:** `ascap`, `bmi_musicusereport`
- **Monthly:** `soundexchange`, `resound`, `cpb`

Response fields: `uuid`, `status` (`pending` → `success`), `download_url`
(populated only once `status` is `success`), `date_created`, plus echoes of
`station`, `stream`, `year`, `month_or_quarter`, `report_type`.

```bash
# Queue an ASCAP report for 2022 Q1
curl -X POST -H "Authorization: Token <your API key>" \
  https://api.radiomast.io/v1/analytics/reports/ \
  -d station=d30e4c77-6631-4697-99c6-278f9cff4635 \
  -d report_type=ascap -d month_or_quarter=q1 -d year=2022
# → "status": "pending", "download_url": ""

# Poll until ready
curl -X GET -H "Authorization: Token <your API key>" \
  https://api.radiomast.io/v1/analytics/reports/
# → "status": "success", "download_url": "https://nyc3.digitaloceanspaces.com/..."
```

The `download_url` is a presigned object-storage link (`X-Amz-Expires=86400`, so
roughly 24 hours). Download it with `--content-disposition` to preserve the
report's real filename:

```bash
wget --content-disposition "<download_url>"
# → 'ascap_2022_q1.txt' saved
```

Report content requirements (which metadata fields each style needs, which
columns must be filled in manually) are documented in the `radiomast-streaming`
skill under `references/analytics-and-reports.md`.

> `cpb` is being discontinued along with the Corporation for Public Broadcasting
> and replaced by NPR Cadence. Past CPB reports remain downloadable until
> 2026-10-01. NPR Cadence and Raw Log archiving are enabled per-stream in the
> Analytics **Settings** tab, are generated on the 1st of each month, and only
> cover months *after* the setting was turned on.

## Time series vs aggregate

Time series returns one datapoint per day per series inside the range. Aggregate
returns one datapoint per series for the entire range, totalled or averaged.
The dashboard demonstrates both: the Listener Sessions graphs are the time-series
endpoint; the summary table beneath them is the aggregate endpoint.
