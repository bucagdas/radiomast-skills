# Backup Streams and Redundant Ingest

A Backup Stream is a second Radio Mast stream that listeners are fed if the
primary stream's **encoder disconnects**. Combined with a second ingest server in
a different region, it protects against ISP and regional network problems on the
broadcaster's side.

**Configure:** Streams → *stream* → **Configuration** tab → **Backup Stream**.

Not supported on HLS.

## Redundant ingest setup

1. Create **two** streams on the account.
2. Configure the encoder to broadcast to **both**, using **two different ingest
   servers**. Hostnames are listed in Stream Connection Details on any stream's
   Overview tab.
3. In each stream's Configuration tab, designate the **other** stream as its
   backup.

Use ingest servers in **two different regions** so the pair routes around
regional ISP trouble. The docs' example for a European encoder: one stream to
`ingest-ams.radiomast.io` (Amsterdam), the other to `ingest-fra.radiomast.io`
(Frankfurt).

### Configuration summary

**Main stream**
- Encoder: codec MP3 or AAC, any bitrate
- Radio Mast: Backup Stream → the alternate stream

**Alternate ("backup") stream**
- Encoder: **same codec and bitrate** as the main stream
- Radio Mast: Backup Stream → the main stream

The backup's own listener capacity can be minimal — the primary's capacity is
what gets used, so a low-capacity assignment is recommended for the backup.

## Failover behaviour

Failover triggers **when encoder connectivity is lost**, switching listeners to
the backup stream.

When connectivity returns, **only new listeners** are directed back to the
primary; existing sessions stay on the backup to minimise disruption.

Audible artifacts at the moment of failover:

- **AAC streams:** audio typically skips slightly backwards or forwards in time.
- **MP3 streams:** a short "blurp", then a skip.

## Limitations

- Backup Streams must themselves be hosted on the Radio Mast Streaming Network.
- Codec and bitrate should match the primary.
- **Failover only occurs on encoder disconnect — not on silence.** A silent but
  connected encoder will not trigger failover. Use Stream Monitoring's silence
  detection to be alerted about that case (`radiomast-monitoring` skill).

## What this is and is not for

Backup Streams address problems on **your** side of the connection — chiefly ISP
outages where parts of the internet stay reachable while others do not.

Radio Mast **already** runs redundant ingest servers within each region, so
individual server failures are handled automatically for every broadcaster with
no configuration. Backup Streams add protection beyond that, at the level of your
own connectivity.
