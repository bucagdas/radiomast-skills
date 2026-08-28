# Custom Ads (Preroll and Postroll)

Server-side audio insertion: a **preroll** plays when a listener connects, before
the live stream is heard; a **postroll** plays after a listener hits a time limit.

Because insertion happens server-side, ads are heard on **any** device or player
that can play the stream — no player-side code required.

All ads are your own content. Radio Mast does not alter streams or insert
third-party advertising.

Streaming Network only.

## Uses

- Station callsign or jingle before the stream starts (preroll)
- A message when a listener exceeds a time limit (postroll)
- Different messages per city or country (dynamic ads)

## Static ads via the dashboard

1. Log in and select the radio station.
2. **Streams** in the left nav → **Custom Ads**.
3. **Create an Ad**.
4. Name it and upload an audio file.
5. Choose which stream(s) it applies to — this sets it as a **preroll** on those
   streams.
6. **Save Ad**.

Changes take up to **30 seconds** to apply.

## Requirements

**Stream codec:** MP3, AAC, HE-AAC v1, and HE-AAC v2 (AAC+) only. Custom Ads do
**not** play on Ogg Vorbis, FLAC, or Opus streams. They are also **not supported
on HLS** at all.

**Upload formats:** `.mp3`, `.m4a` (AAC), `.aac` (ADTS AAC), `.ogg`, `.flac`.
Uploaded ads are transcoded automatically to match the stream's audio format.

**Size:** under 5 MB.

## Postroll ads

A postroll fires when a listener exceeds a time limit. Time limits can currently
only be imposed through **Custom Listener Authentication**, so postrolls are
necessarily dynamic — there is no static postroll path.

## Dynamic Custom Ads

Advanced; for power users. Ads are selected per listener at connect time via the
Custom Listener Authentication webhook.

When a listener connects to a stream with Custom Listener Authentication
configured, a webhook POST is dispatched. The handler replies with:

- `preroll: <url>` — audio to play before the stream
- `postroll: <url>` — audio to play at the timelimit (requires
  `icecast-auth-timelimit`)

The POST body carries the listener's IP, user agent, referrer, and cumulative
listening durations, which is what makes per-listener targeting possible. Full
parameter list: `custom-listener-authentication.md`.

Unlike dashboard uploads, **dynamically served ads are not transcoded** — the file
at the URL must already match the stream exactly.

### Checklist

- Configure Custom Listener Authentication on the stream and set the webhook URL.
- Return a `preroll: <url>` header pointing at a valid audio file.
- Match the stream's audio format **exactly**: codec, channel count, samplerate,
  and bitrate.
- Keep the file under 5 MB.
- Serve it from a webserver that supplies `ETag` (S3, CloudFront, most hosts do).
  Radio Mast caches ads up to **2 hours**, then revalidates the `ETag`.
- For AAC streams, encapsulate in **ADTS**, not MPEG-4 `.m4a`:
  `ffmpeg input.wav -b:a 128k output.aac`

Examples: <https://github.com/radiomastinc/code-examples>

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| Stream stops playing after the preroll | Ad file's format does not match the stream |
| Preroll never plays | Wrong/missing response header, invalid ad URL, or file larger than 5 MB |
| Nothing happens on an Ogg or FLAC stream | Codec unsupported for Custom Ads |
| Nothing happens on the HLS URL | Custom Ads are not supported on HLS |
