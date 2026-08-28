# Extended Metadata

Extended Metadata carries track fields beyond the traditional `Artist - Title`
pair — such as **Label**, **Year**, and **ISRC**.

This matters for compliance, not cosmetics: **some royalty reports cannot be
completed without it.** SoundExchange-style reports require Artist, Title, Year,
and Label (or ISRC in place of Year and Label); Re:Sound-style reports require
Label in addition to Artist and Title.

## Requirements

- **Rocket Broadcaster Pro** version **1.3.15 or greater**
- Rocket Broadcaster Pro configured to capture metadata from your radio
  automation software
- The automation software must emit **XML or a similarly structured format**
  carrying more than just `artist` and `title`

When those conditions hold, Extended Metadata is enabled **automatically** on
connection to a Radio Mast stream. There is no dashboard toggle to find.

## Supported automation metadata formats

Rocket Broadcaster Pro can capture from:

- iMediaTouch (XML, LMIV)
- WideOrbit Automation for Radio (XML)
- The Radio Experience (XML)
- RCS NexGen (XML)
- RadioBOSS (XML)
- RCS Zetta (XML)
- Audisi GML (XML)
- ENCO DAD (XML)
- RCS Master Control
- Dinesat Pro Radio (XML)

Complete list:
<https://rocketbroadcaster.com/docs/technical-specification.html#metadata-capture>

## Distinguishing the two metadata paths

Do not confuse these:

| | Extended Metadata | Live metadata SSE |
| --- | --- | --- |
| Purpose | Royalty reporting fields | Now Playing display |
| Fields | Artist, Title, Label, Year, ISRC… | `Artist - Title` string |
| Source | Automation software → Rocket Broadcaster Pro | Any encoder |
| Consumed by | Analytics reports | `EventSource` on `<stream-url>/metadata` |

See `analytics-and-reports.md` for which report needs which fields, and the
`radiomast-api` skill's `references/metadata-sse.md` for the SSE feed.

> The docs' "Verifying Extended Metadata" section is marked *Coming soon* — there
> is no documented self-service verification procedure yet. Confirm by generating
> a report that requires the fields and checking the columns are populated.
