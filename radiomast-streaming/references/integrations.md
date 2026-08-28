# Directory and Platform Integrations

Streams can be promoted to internet radio directories, which many radio apps use
as their data source. A distinguishing feature of Radio Mast is that a stream can
be listed in the **Icecast directory and the Shoutcast.com directory
simultaneously**.

Now Playing metadata can additionally be pushed to **TuneIn** via their AIR API.

Directory promotion is **not available for HLS** — neither directory supports it.

## Order of operations (important)

Directory changes propagate slowly and are awkward to correct. Fill in **all**
fields *before* enabling publishing for the first time; changes may take 5–10
minutes to appear.

To change fields **after** publishing: disable publishing, wait **10 minutes**,
make the changes, save the stream, then re-enable publishing.

## Enabling directory publishing

1. Log in → **Streams** on the left.
2. Click the stream → **Configuration** tab.
3. Under **Integrations**, check **"Publish to public internet radio directories"**.
4. Click **Save Stream**.

## Shoutcast.com

Requires an **Auth Hash** obtained from a Shoutcast.com account. Leave the field
blank to skip Shoutcast publishing.

Obtaining one:

1. Register a "freemium" account at
   <https://radiomanager.shoutcast.com/register/serverSoftwareFreemium>. You do
   **not** need to download the Shoutcast server software.
2. Follow the wizard, filling in station information.
3. Click **Go to your Manager**.
4. In the Shoutcast Manager dashboard, click **Settings** on the left.
5. Open the **Advanced** tab and copy the **Authhash**.
6. Paste it into the stream's Configuration tab, in the **Shoutcast.com Auth
   Hash** field.
7. Ensure "Publish to public internet radio directories" is checked and click
   **Save Stream**.

The stream appears in the Shoutcast.com directory within about 5 minutes.

## Icecast directory

Streams listed on <http://dir.xiph.org/> can carry extra fields:

**Genres** — comma- or space-separated.

- Good: `HipHop,Rap,RnB`
- Bad: `Hip Hop` — this gets tagged as two genres, "Hip" and "Hop"

**Description** — a sentence describing the station, shown under the stream name
in the directory.

## TuneIn (AIR API)

Publishes Now Playing artist and title metadata to the TuneIn app and website.

Prerequisites, both obtained from TuneIn directly:

1. Sign up as a broadcaster to list the station:
   <https://tunein.com/broadcasters/>
2. Contact TuneIn for the **Station ID**, **Partner ID**, and **Partner Key** for
   their AIR API: <https://cms.tunein.com/broadcasters/api/>

Then in Radio Mast:

1. **Streams** on the left → click the stream → **Configuration** tab.
2. Under **Integrations**, check **"Publish metadata to TuneIn"**.
3. Enter the Station ID, Partner ID, and Partner Key.
4. **Save Stream**.

Metadata starts publishing at the **next track change** — not immediately.

## Related

To attribute listeners arriving from a directory or app in Analytics, give each
source its own URL with a `?referer=` parameter. See
`analytics-and-reports.md` § Custom referrers.
