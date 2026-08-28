# Live Now Playing Metadata (Server-Sent Events)

Streams on the Radio Mast Streaming Network publish live track metadata over
**HTML5 Server-Sent Events**, for driving a custom player widget or a "now
playing" element on a website.

**Endpoint:** append `/metadata` to the stream's listening URL.

```
https://streams.radiomast.io/<stream-uuid>/metadata
```

Consume it with a standard `EventSource`. Each message carries a JSON payload;
the track string lives under the `metadata` key.

```javascript
document.addEventListener("DOMContentLoaded", function() {
  var stream_url = "https://streams.radiomast.io/9fc0077d-ab22-4f8b-b249-94f4bc65996b";

  try {
    var url = stream_url + "/metadata";
    var eventSource = new EventSource(url);

    eventSource.onmessage = function(event) {
      var metadata = JSON.parse(event.data);
      var artistTitle = metadata['metadata'];
      console.log(artistTitle);
    }
  } catch (error) {
    console.log("EventSource initialization failed");
    console.log(error);
  }
});
```

Notes:

- No API key is involved — this rides on the public stream URL.
- `EventSource` reconnects on its own after a dropped connection; there is no
  need to hand-roll retry logic.
- This is the basic `Artist - Title` feed. Richer fields (Label, Year, ISRC) are
  a separate feature, **Extended Metadata**, which is captured by Rocket
  Broadcaster Pro from radio automation software and used for royalty reports.
  See the `radiomast-streaming` skill, `references/extended-metadata.md`.
- To push Now Playing out to TuneIn instead of consuming it yourself, use the
  TuneIn AIR API integration configured per-stream in the dashboard
  (`radiomast-streaming`, `references/integrations.md`).
