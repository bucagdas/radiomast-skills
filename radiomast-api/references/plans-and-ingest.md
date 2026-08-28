# Billing Plan Slugs and Ingest Servers

## Billing plans

Paid resources created through the API carry a billing plan identified by a short
slug. Everything is billed **hourly**.

### Radio streams

Endpoints `/v1/radiostreams/radiomast` and `/v1/radiostreams/external`.

`streaming_plan` is **deprecated as of 2023-09-20**, when Listener Capacity Pools
were introduced. It no longer needs to be specified when creating streams, and
any value sent is mapped onto the single standard plan `pooled-1`.

Capacity now comes from the pool assigned via `listener_capacity_pool`.

### Monitoring plans

Both stream types enable Stream Monitoring through the nested `monitoring.plan`
field:

| Slug | Effect |
| --- | --- |
| `basic` | Stream uptime monitoring |
| `silence_detection` | Uptime monitoring **and** silence detection |
| `null` | Monitoring disabled |

### Listener Capacity Pools

Pools have **no** explicit plan slug. They are billed from the `max_listeners`
and `quality` chosen at creation. See the `radiomast-streaming` skill,
`references/listener-capacity-pools.md`, for quality tiers and overage rules.

## Ingest servers

Encoders connect to an ingest server — **not** to `streams.radiomast.io`, which
is the listener-facing CDN hostname. Pick the ingest server nearest the encoder;
the stream is still distributed worldwide regardless of which one is chosen.

| Hostname | Location |
| --- | --- |
| `yyz.ingest.radiomast.io` | Toronto, Canada |
| `mia.ingest.radiomast.io` | Miami, USA |
| `lax.ingest.radiomast.io` | Los Angeles, USA |
| `ams.ingest.radiomast.io` | Amsterdam, Netherlands |
| `fra.ingest.radiomast.io` | Frankfurt, Germany |
| `blr.ingest.radiomast.io` | Bangalore, India |
| `sin.ingest.radiomast.io` | Singapore |

Standard source port is `8000`; `80` also accepts connections and is the value
some hardware encoder guides use. If a firewall blocks one, try the other.

### Deprecated hostname scheme

Before Q2 2024 the scheme was `ingest-$region.radiomast.io` (e.g.
`ingest-yyz.radiomast.io`). Those hostnames are **deprecated but still
supported** for backwards compatibility. Prefer the `$region.ingest.` form in new
work; do not "fix" existing configurations that use the old form purely for
style.

> Note the asymmetry: the ingest list above has seven locations, while listener
> edge servers additionally include Sydney, Australia. Sydney is an edge/CDN
> location, not a documented ingest endpoint.
