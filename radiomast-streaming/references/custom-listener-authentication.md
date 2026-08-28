# Custom Listener Authentication Webhook

Makes a stream private. When a listener connects, Radio Mast POSTs to a URL you
control; the response decides whether that listener is admitted. This is the hook
for integrating any existing subscription or account system.

Included in all streaming plans. Code samples (PHP and Python):
<https://github.com/radiomastinc/code-examples>

**Configure:** Streams → *stream* → **Configuration** tab → Listener
Authentication → **Custom** → enter the webhook URL → **Save Stream**.

## Webhook specification

- Method: **HTTP POST**
- Body: URL-encoded form data, `Content-Type: application/x-www-form-urlencoded`
  — **not** JSON
- Both `http://` and `https://` webhook URLs are accepted
- To **admit** the listener the response must carry the header
  `icecast-auth-user: 1`. Anything else — including a missing header — denies with
  `HTTP 401 Unauthorized`.

### POST parameters

| Parameter | Meaning |
| --- | --- |
| `action` | Always `listener_add` |
| `mount` | Path the listener requested, **including query string** (e.g. `/mystream?token=1234`) |
| `server` | Local IP of the Radio Mast streaming edge server |
| `port` | Port the listener connected to |
| `ip` | Listener's IP address |
| `user` | Username supplied by the listener via HTTP Basic auth, if any |
| `pass` | Password supplied by the listener, if any |
| `client` | Unique 64-bit integer identifying this listener for the life of the connection |
| `agent` | Listener's HTTP `User-Agent` |
| `referrer` | Listener's HTTP `Referer` |
| `listener-count` | Current listener count, **excluding** the pending listener |
| `listener-duration-1day` | This listener's cumulative seconds on this stream over 24 hours |
| `listener-duration-7day` | This listener's cumulative seconds on this stream over 7 days |

### Response headers

| Header | Effect |
| --- | --- |
| `icecast-auth-user: 1` | Admit the listener |
| `icecast-auth-user: 0` | Deny the listener |
| `icecast-auth-timelimit: <seconds>` | Disconnect this listener after N seconds |
| `icecast-auth-redirect: <url>` | On denial, send the listener to this audio URL instead |
| `preroll: <url>` | Play this audio file before the stream for this listener |
| `postroll: <url>` | Play this audio file when the timelimit is hit (**requires** `icecast-auth-timelimit`) |

## Recommended token pattern

Generate a unique, short-lived token per user and append it to the stream URL as
a query parameter:

```
https://streams.radiomast.io/9fc0077d-ab22-4f8b-b249-94f4bc65996b?token=12345
```

The webhook then receives `mount` =
`9fc0077d-ab22-4f8b-b249-94f4bc65996b?token=12345`; parse the token out and
validate it. The docs recommend tokens that expire after a few hours.

## Timelimits

```http
HTTP/1.1 200 OK
icecast-auth-user: 1
icecast-auth-timelimit: 3600
Connection: close
```

This kicks the listener after one hour. **Most players auto-reconnect**, which
re-fires the webhook — so a timelimit alone does not end a session permanently.
To make it stick, deny the follow-up request with `icecast-auth-user: 0`.

## Redirection on denial

When denying, `icecast-auth-redirect` sends the listener to alternative audio —
a static file explaining why access was refused, or another live stream:

```
icecast-auth-redirect: https://www.example.com/subscribe_now.mp3
icecast-auth-redirect: https://streams.radiomast.io/9fc0077d-ab22-4f8b-b249-94f4bc65996b
```

## Dynamic Custom Ads

`preroll:` and `postroll:` headers let each listener hear a different ad — by
city, country, user agent, subscription tier, or anything else derivable from the
POST parameters.

Hard requirements:

- The ad's audio format must match the stream **exactly**: codec, bitrate,
  channel count, and samplerate. A mismatch typically makes playback stop right
  after the ad.
- Files must be **under 5 MB**.
- Serve ads from a webserver that sends `ETag` — Radio Mast caches ads for up to
  **2 hours** and revalidates against the `ETag`. S3 and CloudFront do this
  automatically.
- **AAC ads must be in ADTS containers**, not MPEG-4 `.m4a`. ADTS is the standard
  for online AAC streams. Convert with FFmpeg:

  ```bash
  ffmpeg input.wav -b:a 128k output.aac
  ```

  HE-AAC v1 and HE-AAC v2 (AAC+) streams need ad files in the matching format.

See also `custom-ads.md` for the dashboard-uploaded (static) ad path.

## Monitoring an authenticated stream

Stream Monitoring can still check **uptime** on an authenticated stream, but
**silence detection will not work** — the monitor does not know the extra
parameters needed to authenticate.

Workaround: have the webhook backend accept a dedicated monitoring token, then
point monitoring at a URL carrying it:

```
https://streams.radiomast.io/example?internal_monitoring=secretpassword
```

## Worked example: weekly listening cap

Implementing a cumulative time limit, per the docs:

1. Read `listener-duration-7day` from the POST body.
2. If it exceeds the weekly allowance, deny with `icecast-auth-user: 0` and set
   `icecast-auth-redirect` to an MP3 announcement — e.g. inviting the listener to
   upgrade to a premium account.
3. Optionally cap the individual session too with
   `icecast-auth-timelimit: <secs>`.
4. If a timelimit is set, `postroll: <url>` can play a message when the listener
   reaches it.
