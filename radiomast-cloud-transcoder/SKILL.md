---
name: radiomast-cloud-transcoder
description: "Use when working with Radio Mast Cloud Transcoder: converting an Icecast, Shoutcast, RSAS or HLS audio stream to a different codec or bitrate in the cloud, choosing input and output formats from the supported codec matrix (MP3, AAC, HE-AAC v1/v2, Ogg Opus, Ogg Vorbis, Ogg FLAC), picking a transcoder region, and outputting to the Radio Mast Streaming Network or an external Icecast server. Also use when a stream needs a lower-bitrate mobile variant, or when someone asks how to produce an HLS output."
compatibility: "Icecast/Shoutcast/HLS input, Icecast output. Verified against www.radiomast.io/docs/cloud-transcoder (captured 2026-08-28)."
---

# Radio Mast Cloud Transcoder

Takes an existing Icecast, Shoutcast, or HLS stream and re-encodes it to a
different codec and bitrate. Output goes either to a stream on the Radio Mast
Streaming Network or to an external Icecast server.

The input stream does **not** have to be hosted on Radio Mast — any reachable
HTTP/Icecast/Shoutcast/HLS stream URL works.

Setup is instant with no setup fee; billing is **hourly**.

Cloud Transcoder output streams can be monitored for uptime and silence with
Stream Monitoring (`radiomast-monitoring` skill).

## Why use one

The main case is serving mobile listeners from a single high-quality source: keep
one high-bitrate stream for desktop and dedicated listeners, and transcode a
low-bitrate variant for mobile. Modern codecs — especially HE-AAC v2 (AAC+) —
sound good at very low bitrates, which cuts listeners' mobile data usage and
reduces dropouts and buffering on congested or weak cellular connections.

The fast setup also makes it cheap to experiment with codec/bitrate combinations
before committing.

**Quality caveat:** transcoding from a higher bitrate to a lower one loses audio
quality. Transcoding never adds information back — always transcode *down* from
the best available source, never chain lossy conversions.

## Codec support

| Codec | Input | Output | Bitrates |
| --- | --- | --- | --- |
| MP3 | yes | yes | 16–320 kbps |
| AAC | yes | yes | 16–320 kbps |
| HE-AAC v2 (AAC+) | yes | yes | 16–320 kbps |
| HE-AAC v1 | yes | yes | 16–320 kbps |
| Ogg Opus | yes | yes | 16–320 kbps |
| Ogg Vorbis | yes | yes | 16–320 kbps |
| **Ogg FLAC** | yes | **no** | — |

Ogg FLAC can be transcoded **from**, but not **to**. There is no path to produce
a lossless output — which follows, since transcoding cannot restore what a lossy
input discarded.

## Stream and server type support

| Stream / server type | Input (from) | Output (to) |
| --- | --- | --- |
| Radio Mast Streaming Network | yes | yes |
| Icecast | yes | yes |
| Shoutcast 1 | yes | yes |
| **Shoutcast 2** | yes | **no** |
| RSAS | yes | yes |
| **HLS** | yes | **no*** |

**\* To get an HLS output**, do not look for an HLS output option — there isn't
one. Output a regular Icecast **MP3 or AAC** stream onto the Radio Mast Streaming
Network. Every AAC and MP3 stream on Radio Mast is automatically available as HLS
at `<stream-url>/hls.m3u8`, at no extra charge. See the `radiomast-streaming`
skill, `references/hls.md`.

## Regions

A transcoder instance can be created in:

- Toronto, Canada
- San Francisco, USA
- New York, USA
- London, UK
- Singapore

Place the transcoder **close to the input stream's origin** (and ideally the
listeners) to minimise latency and reduce the network distance the audio travels.
The setup wizard's guidance is to choose the server location closest to where the
input stream is located.

> These regions are the transcoder's own; they are a **different and shorter
> list** than the Streaming Network's ingest servers (Toronto, Miami, Los Angeles,
> Amsterdam, Frankfurt, Bangalore, Singapore). Do not assume a region exists for
> both.

## Setup

1. **Create** — log in, select **Transcoders** in the left menu, click
   **Create a Transcoder**.
2. **Name and input** — give it a descriptive name (if you will run more than one,
   encode the origin and output format in the name). Under **Input Stream**,
   either paste a direct stream URL for an external source, or pick a Radio
   Mast-hosted stream from the dropdown.
3. **Output format** — under **Transcoder Settings**, choose output codec,
   bitrate, channels, and samplerate. Choose the **Region** closest to the input
   stream.
4. **Destination** — send the output to an external Icecast server, or host it on
   Radio Mast as a new stream or an existing one. Click **Create Transcoder**.
5. **Access** — the transcoder stream appears under the **Streams** menu of the
   station it was created in. Clicking it gives access to monitoring, listener
   statistics, and configuration for the output stream.

## Not in the API

The Radio Mast API does not yet cover Cloud Transcoders — the docs list them as
planned future coverage alongside alerting. Transcoders are dashboard-only for
now. See the `radiomast-api` skill for what the API does cover.
