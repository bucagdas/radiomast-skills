# HLS

HLS is available on **all AAC and MP3 streams** on the Streaming Network at no
extra charge, with no encoder changes and no manual configuration. Every such
stream is served over traditional HTTP **and** HLS simultaneously, so HLS can be
adopted for mobile listeners without disturbing existing ones.

## Getting the HLS URL

Append `/hls.m3u8` to the direct stream link:

```
https://streams.radiomast.io/<stream-uuid>/hls.m3u8
```

It is also shown as "HLS Link" on the stream's **Overview** tab.

Recommended encoder codec for HLS: AAC, HE-AAC v1, or HE-AAC v2 (AAC+).

## Why HLS for mobile

**Resilience.** HLS delivers audio in segments, so a player can retry an
interrupted download and stitch segments together without an audible gap. This
matters on mobile, where cellular dead zones, Wi-Fi interference, and Wi-Fi ↔
cellular handoffs interrupt connections far more than on wired links.

**Battery life.** Shorter, bursty segment downloads let the RF baseband sleep
more of the time, reducing power draw during playback.

**The cost: latency.** HLS adds roughly **30 seconds** of audio delay. This is
mandated by the protocol — the buffer is what lets playback survive longer
network disruptions.

## Playback compatibility

Excellent on mobile; limited native support on desktop browsers. An HLS URL
**cannot** be played directly in most desktop browsers — a JS player such as
HLS.js is required there.

| Platform / Player | AAC | MP3 | Notes |
| --- | --- | --- | --- |
| iOS apps | Yes | Yes | Well supported by Apple's AVPlayer |
| iOS Safari / Chrome | Yes | Yes | Native playback works. HLS.js does **not** work out of the box (no MediaSource Extensions) but can be configured to fall back to native playback. |
| Android apps | Yes | Yes | Most Android audio apps use Google ExoPlayer, which supports HLS |
| Android Chrome | Yes | **No** | Native MP3 HLS unsupported by Chrome on Android; works via HLS.js |
| Desktop browsers (Windows, macOS) | Limited | Limited | Chrome and Edge have no native HLS. Use HLS.js. Safari on macOS is the only desktop browser with native support. |
| VLC | Yes | Limited | MP3 HLS needs VLC 3.0.17.4 or newer. Desktop and mobile. |
| Roku Streaming Stick+ | Yes | No | |
| Bluesound Node 2i | Yes | No | |

For mobile apps, HLS is the recommended protocol — both ExoPlayer (Android) and
AVPlayer (iOS) support it natively.

The Radio Mast Player Widget is slated to serve HLS automatically to mobile
listeners where playback is supported.

## Feature support gaps

Not every Streaming Network feature works on HLS yet:

| Feature | HLS | Notes |
| --- | --- | --- |
| Analytics | Yes | Integrated seamlessly |
| Geoblocking | Yes | |
| Custom Listener Authentication | Yes | |
| Backup Streams | **No** | |
| Custom Ads | **No** | Neither preroll nor postroll is supported on HLS |
| Directory promotion | N/A | Icecast and Shoutcast directories do not accept HLS |

## Analytics accuracy

HLS listener statistics flow into Analytics normally, but because of how the
protocol works, **HLS session durations are only accurate to within 30 seconds**.
Keep that in mind when comparing TLH across HTTP and HLS listeners.
