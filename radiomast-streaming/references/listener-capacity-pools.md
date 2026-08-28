# Listener Capacity Pools

A Listener Capacity Pool is shared simultaneous-listener capacity spanning
multiple streams on an account. Streams assigned to the same pool draw from one
reserved capacity, which removes per-stream capacity management and reduces
unused headroom. Purchased capacity is dedicated and reserved.

Exclusive to streams hosted on the Radio Mast Streaming Network.

**Where:** dashboard → **Pools** (top of the Radio Stations dashboard). To see
which pool a stream uses: **Streams → <stream> → Configuration**.

A pool is created automatically at signup when streaming is included.

## Settings

All three take effect immediately when changed.

| Setting | Meaning |
| --- | --- |
| Listener capacity | Simultaneous listener slots, shared across every stream on the pool |
| Quality | Maximum audio bitrate permitted for streams on this pool |
| Overage policy | What happens when capacity is reached |

### Quality tiers

Streams on one pool may use different bitrates, but each must stay under the
pool's ceiling.

| Tier | Ceiling | Intended for |
| --- | --- | --- |
| Standard | up to 192 kbps | Most voice and music broadcasts; recommended default |
| High | up to 320 kbps | Music-focused professional broadcasts |
| Lossless (FLAC) | variable, nominally up to ~1500 kbps | Ogg FLAC streams — these **require** a Lossless pool |

Cost tip from the docs: running several streams of differing quality is often
cheaper on a **single High pool** than on separate Standard and High pools.

### Overage policy

| Option | Behaviour |
| --- | --- |
| Deny new listeners | New connections refused once at capacity. No overage charges. |
| Allow and incur overage | Connections continue; overage billed. |

Either way an email notification fires when the pool hits capacity, and the pool
can be upgraded at any time.

**Overage pricing:** $0.10 per listener slot per day beyond the chosen capacity,
accrued hourly and calculated on the **95th percentile** of listeners above
capacity.

Worked example from the docs: a Standard pool with capacity 800 whose 95th
percentile listenership peaks at 1000 over a day incurs
`$0.10 × (1000 − 800) = $20` for that day.

## API behaviour

The Radio Streams API was updated for pools in a backwards-compatible way:

- Creating a Radio Mast stream with a discontinued `streaming_plan` maps it onto
  `pooled-1`, the single standard plan.
- Omitting `listener_capacity_pool` at creation assigns the account's **first**
  pool.
- If the account has no pool at all, one is created automatically on first stream
  creation and assigned.

Find pool UUIDs through the browseable API at
`https://api.radiomast.io/api-auth/login/?next=/v1/radiostreams/radiomast/`, or
the Pools page.

## Sharing with collaborators and teams

Pools are **implicitly** shared for use on new streams within a station, with any
collaborators and teams that have access to that station. Collaborators may
create streams using any pool already in use inside that station, but may **not**
change which pool a station is assigned. For stations with many streams, the
owner should create an initial set of streams using each pool the team is meant
to have available. See the `radiomast-user-management` skill.

## Migration history (pre-September 2023 accounts)

Fixed per-stream listener limits were discontinued; existing capacity was merged
into pools on 2023-09-20 at no additional cost, with bills designed to stay the
same.

| Before September 2023 | September 2023 onward |
| --- | --- |
| Per-stream plans with fixed listener caps | Pools with adjustable quality and capacity (from $20/month) + $15/month per stream + optional overage |

Accounts with streams at differing bitrates received one pool per corresponding
quality tier — e.g. a 128 kbps MP3 stream plus an Ogg FLAC stream became a
Standard pool and a FLAC pool. Streams at 192 kbps or below went to Standard.
