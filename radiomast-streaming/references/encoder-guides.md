# Encoder Configuration Guides

Radio Mast accepts any **Icecast 2 source protocol** encoder. Below are the
vendor-specific walkthroughs published in the docs.

## Finding connection details (all encoders)

Log in → **Streams** on the left → click the stream → under **Broadcast Live**,
click **Other Encoder**. This shows hostname choices, port, mount, username, and
password. Keep it open while configuring.

Common values:

- Server type: **Icecast 2**
- Port: `8000` (port `80` also accepts connections)
- Username: usually `source`
- Mount: the stream UUID — **some encoders require a leading `/`**

Ingest hostnames: `yyz` Toronto · `mia` Miami · `lax` Los Angeles · `ams`
Amsterdam · `fra` Frankfurt · `blr` Bangalore · `sin` Singapore, in the form
`<region>.ingest.radiomast.io`. The older `ingest-<region>.radiomast.io` form
still works and appears in some of the guides below.

---

## Rocket Broadcaster

Radio Mast's own encoder (Windows), with the tightest integration.

**Fastest path:** in the Radio Mast account, click the stream name, then the
**Connect with Rocket** button under Broadcast Live. This launches and configures
Rocket Broadcaster automatically. Then click **Start Broadcast**.

**Manual configuration** — Broadcast → Streams…:

| Field | Value |
| --- | --- |
| Name | Any nickname |
| Server Type | `Icecast 2` |
| Hostname or IP | Nearest ingest server (e.g. `ingest-yyz.radiomast.io`) |
| Port | `8000` |
| Mount | From the API/dashboard |
| Username | From the API/dashboard (typically `source`) |
| Password | From the API/dashboard |
| Network Interface | `Default` |
| Audio Codec | e.g. `MP3 (Low Quality)`, or `AAC (High Quality)` |

**Test Stream** runs a diagnostic before going live — use it to confirm
credentials rather than debugging blind.

### The audio capture gotcha

Rocket Broadcaster has **two capture channels**:

- **Audio Input** — microphone or line-in
- **Other Applications** — desktop audio from other apps on the PC

**Mute whichever is unused**, via the small blue speaker icon beneath it. Failing
to do so is the usual cause of a feedback loop when broadcasting and monitoring on
the same machine. Also verify capture devices under **Options → Preferences**.

### Quality and Pro features

- Set **Audio Codec → AAC (High Quality)** for a better quality-per-bitrate
  balance, which also reduces mobile listeners' data usage.
- **Rocket Broadcaster Pro** adds a built-in Broadcast Processor
  (Broadcast → Audio Effects → Broadcast Processor) and metadata capture from
  radio automation systems (required for Extended Metadata).
- Best practices for 24/7 operation:
  <https://www.rocketbroadcaster.com/docs/best-practices/>

---

## Barix Instreamer

Settings are split across **two** pages, which is the main source of confusion.

**Page 1 — Configuration tab** (visit the device's IP in a browser):

- Under **Shoutcast/Icecast Settings**, set **Radio Path** to the stream's
  **mount**.
- Under **Streaming Destinations**:
  - Conn. type: `Icecast Source`
  - IP address or domain name: `ingest-yyz.radiomast.io` (or nearest)
  - Port: `80`

**Page 2 — Advanced Settings → Security:**

- There is a field labelled **"Icecast/Shoutcast"**. Despite the name, **this is
  the password field** for Icecast connections. Enter the stream password here.

Click **Apply**. Check the **Home** tab — VU meters should move within a few
seconds of connecting. Verify with the **Listen** button on the stream's Overview
tab.

**Troubleshooting:** some firewalls block port 80 — try `8000`.

---

## Barix Instreamer ICE

A **different model** from the Instreamer above; use this section only for the ICE.

Visit the device's IP → **Stream** tab → **Edit**:

| Field | Value |
| --- | --- |
| Input Source | Line IN |
| Encoder Type | AAC |
| Sampling Rate | 44.1 kHz |
| Bit Rate Type | Constant Bit Rate (CBR) |
| Bitrate | 128 kbps |
| Server Type | `Icecast Source` (selecting this reveals more fields) |
| Icecast Name | A stream name; shown in some players |
| Mount Point | From connection details — **you may need to omit the leading `/`** |
| Remote URL | `ingest-yyz.radiomast.io` or nearest |
| Audio Port | `80` or `8000` |
| Username | From connection details |
| Password | From connection details |

Click **OK/Apply**. On the **Home** tab, VU meters should move and Status should
read **STREAMING**. A "Stream Offline" error from Radio Mast means the settings
need rechecking.

Manual: <https://help.barix.com/instreamerice/user-manual>

---

## SAM Cast (and SAM Broadcaster)

The interface is similar in SAM Broadcaster, so these steps largely transfer.

### Encoder

1. **Encoders** button at the bottom of the main window.
2. Click **+** → Select Plugin → **MP3 (LAME_ENC)**.
3. Leave Bitrate `128 kbps`, Mode `Stereo`, Sampling rate `Auto`.
4. **Server Details** tab:

| Field | Value |
| --- | --- |
| Server Type | IceCast, then select **IceCast 2** |
| Server IP | `yyz.ingest.radiomast.io` or nearest |
| Server Port | `8000` |
| Username | From connection details |
| Password | From connection details |
| Mount | From connection details — **must start with a slash** |

Under **Station Details**, customise freely but **do not modify the Caption
template or URL Append template**.

5. **OK**, then select the encoder and press **Play** to connect and go live.

### Better codecs

- AAC: choose plugin **aacPlusv2**, Codec `AAC`, Quality `High Quality`,
  Format `AAC: 128 kb/s, 44.1 kHz, Stereo`
- Low-bitrate mobile: plugin **aacPlus v2**, Codec `aacPlusv2`,
  Quality `High Quality`, Format `aacPlus: 48 kb/s, 44.1 kHz, Parametric Stereo`

### Statistics Relay (live listener count in SAM)

First build the bare hostname: on the stream's **Overview** tab, scroll to
**Advanced Links** → **Icecast-compatible Status Page**. Copy the URL and strip
`http://` and the trailing slash, leaving e.g.
`65db624f-099f-4ae3-b54b-42743bac21ed.icecast.radiomast.io`.

Then: main window → **Statistics** → **+** → **Icecast2 statistic relay**:

| Field | Value |
| --- | --- |
| Host | The bare hostname built above |
| Port | `80` |
| Username | `source` |
| Password | The stream password |
| Alias | The stream mount, e.g. `/65db624f-099f-4ae3-b54b-42743bac21ed` |

**OK** — the live listener count should begin appearing in the Statistics graph.

### Troubleshooting

- Recheck every value against the account's connection details.
- Firewalls may block port 80 **or** 8000; Radio Mast accepts both, so try the
  other.
- Firewalls that block unencrypted connections are a known pain point here; the
  docs recommend Rocket Broadcaster Pro for a guaranteed secure connection.
