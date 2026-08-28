---
name: radiomast-streaming
description: "Use when working with the Radio Mast Streaming Network: hosting Icecast-compatible internet radio streams, choosing codecs (MP3, AAC, HE-AAC v1/v2, Ogg Opus/Vorbis/FLAC), connecting an encoder to an ingest server, listening and HLS URLs, Listener Capacity Pools and overage, Analytics and royalty reports, geoblocking, custom preroll/postroll ads, custom listener authentication webhooks, backup streams and redundant ingest, Icecast/Shoutcast/TuneIn directory publishing, extended metadata, and the 99.99% uptime SLA. Also use when a listener cannot connect, an encoder will not authenticate, a preroll fails to play, or a stream needs to be made private."
compatibility: "Icecast 2 source protocol; any Icecast-compatible encoder. Verified against www.radiomast.io/docs/streaming-network (captured 2026-08-28)."
---

# Radio Mast Streaming Network

Icecast-compatible audio stream hosting for internet radio and live events,
delivered over a global CDN with automatic geo-routing. Broadcasters push with any
Icecast 2 source encoder; listeners play over HTTPS or HLS.

## Key URLs and hostnames

| Purpose | Form |
| --- | --- |
| Listening URL (public, shareable) | `https://streams.radiomast.io/<stream-uuid>` |
| HLS URL | `https://streams.radiomast.io/<stream-uuid>/hls.m3u8` |
| Live metadata (SSE) | `https://streams.radiomast.io/<stream-uuid>/metadata` |
| Icecast-compatible status page | `<stream-uuid>.icecast.radiomast.io` |
| Encoder ingest | `<region>.ingest.radiomast.io`, port `8000` (or `80`) |

**Do not point encoders at `streams.radiomast.io`** — that is the listener-facing
CDN. Encoders connect to an ingest server.

Ingest regions: `yyz` Toronto · `mia` Miami · `lax` Los Angeles · `ams` Amsterdam
· `fra` Frankfurt · `blr` Bangalore · `sin` Singapore. Choose the one nearest the
encoder; worldwide distribution is automatic either way. The pre-Q2-2024 scheme
`ingest-<region>.radiomast.io` is deprecated but still supported.

Listener edge locations additionally include Sydney, Australia.

## Codecs

Supported: **MP3, AAC, HE-AAC v1, HE-AAC v2 (AAC+), Ogg Opus, Ogg Vorbis, Ogg FLAC.**

Codec choice constrains several features — check before promising one:

| Feature | MP3 | AAC family | Ogg Opus / Vorbis | Ogg FLAC |
| --- | --- | --- | --- | --- |
| HLS | yes | yes | no | no |
| Custom Ads (pre/postroll) | yes | yes | no | no |
| Requires a Lossless-quality pool | no | no | no | **yes** |

AAC is the general recommendation for sound quality per bitrate; HE-AAC v2 (AAC+)
for low-bitrate mobile delivery.

## Getting a stream on air

1. Create a stream in the dashboard (**Streams → Configuration**) or via the API
   (`radiomast-api` skill).
2. Read the connection details: **stream → Broadcast Live → Other Encoder**
   gives hostname, port, mount, username (usually `source`), password.
   Rocket Broadcaster users can instead click **Connect with Rocket** for
   one-click configuration.
3. Point the encoder at an ingest server with those credentials. Server type is
   **Icecast 2**. Some encoders require the mount to be prefixed with `/`.
4. Verify with the **Listen** button on the stream's Overview tab.

Per-encoder walkthroughs (Rocket Broadcaster, Barix Instreamer, Barix Instreamer
ICE, SAM Cast) are in `references/encoder-guides.md`.

## Feature map

| Topic | Reference |
| --- | --- |
| Capacity, quality tiers, overage billing, pool migration | `references/listener-capacity-pools.md` |
| HLS delivery, player/platform compatibility matrix, feature gaps | `references/hls.md` |
| Private streams, auth webhook spec, timelimits, redirection | `references/custom-listener-authentication.md` |
| Preroll/postroll ads, dynamic per-listener ads, ADTS requirement | `references/custom-ads.md` |
| Listener session analytics, royalty reports, custom referrers | `references/analytics-and-reports.md` |
| Country allow/deny lists | `references/geoblocking.md` |
| Failover, redundant ingest across regions | `references/backup-streams.md` |
| Icecast/Shoutcast directories, TuneIn AIR metadata | `references/integrations.md` |
| Label/Year/ISRC metadata for royalty reporting | `references/extended-metadata.md` |
| Uptime guarantee, service credits, exclusions | `references/sla.md` |
| Rocket Broadcaster, Barix, SAM Cast setup | `references/encoder-guides.md` |

Related skills: `radiomast-api` (programmatic control), `radiomast-monitoring`
(uptime alerting), `radiomast-cloud-transcoder` (format conversion),
`radiomast-user-management` (sharing stations with collaborators).

## Pricing shape

Since September 2023: **$15/month per stream** + a **Listener Capacity Pool**
(from $20/month, priced by capacity and quality) shared across streams, with
optional overage at **$0.10 per listener slot per day**. Analytics is **$10/month**
per stream. All billing is hourly, minimum one hour.

## Diagnostic quick reference

| Symptom | Likely cause |
| --- | --- |
| Encoder will not connect | Wrong hostname (using `streams.` instead of `<region>.ingest.`); missing leading `/` on mount; firewall blocking port 80 or 8000 — try the other |
| Listeners get HTTP 401 | Custom Listener Authentication is on and the webhook is not returning `icecast-auth-user: 1` |
| Listeners blocked by region | Geoblocking allow/deny list — applies to new connections only |
| Stream stops right after the preroll | Ad file's codec/bitrate/samplerate/channels do not exactly match the stream |
| Preroll never plays | Ad over 5 MB, bad URL, missing `preroll:` response header, or a non-MP3/AAC stream |
| New listeners rejected at peak | Pool at capacity with overage policy set to "deny new listeners" |
| Silence detection unavailable | Stream uses Custom Listener Authentication — see that reference for the monitoring-token workaround |
