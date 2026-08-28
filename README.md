# Radio Mast Skills

[Agent Skills](https://docs.claude.com/en/docs/claude-code/skills) for working with
the [Radio Mast](https://www.radiomast.io) streaming audio platform — stream
hosting, monitoring, the REST API, cloud transcoding, remote encoder management,
and account sharing.

Each skill loads only when a task actually touches its subject, so the reference
material stays out of context until it is relevant.

## Skills

| Skill | Covers |
| --- | --- |
| [`radiomast-streaming`](radiomast-streaming/) | Streaming Network: codecs, ingest servers, HLS, Listener Capacity Pools, analytics and royalty reports, geoblocking, custom ads, listener authentication, backup streams, directory integrations, SLA, encoder setup |
| [`radiomast-api`](radiomast-api/) | REST API at `api.radiomast.io/v1`: token auth, stations and streams, monitoring status, analytics queries, report generation, billing plan slugs, live metadata over SSE |
| [`radiomast-monitoring`](radiomast-monitoring/) | Stream Monitoring: uptime criteria, HTTP/ping/silence tests, alert policies and contacts, escalation, alert webhooks, filtering monitor traffic from listener stats |
| [`radiomast-cloud-transcoder`](radiomast-cloud-transcoder/) | Cloud Transcoder: codec and stream-type support matrices, regions, setup, producing an HLS output |
| [`radiomast-encoder-management`](radiomast-encoder-management/) | Remote Encoder Management: linking Rocket Broadcaster, Encoder IDs, the Master Encoder Key |
| [`radiomast-user-management`](radiomast-user-management/) | Station sharing, Teams, the Collaborator role, how shared stations interact with alert policies and capacity pools |

Larger skills split detail into `references/` files that the skill points to, so
the entry point stays short.

## Install

Copy the skill directories into your personal skills directory:

```bash
git clone https://github.com/bucagdas/radiomast-skills.git
cp -R radiomast-skills/radiomast-* ~/.claude/skills/
```

Or install a subset — each skill directory is self-contained. Cross-references
between skills degrade gracefully if a related skill is not installed.

For a single project instead of your whole account, copy them into
`.claude/skills/` inside the project.

Skills are also supported by the Claude Agent SDK and the Claude API; see the
[skills documentation](https://docs.claude.com/en/docs/claude-code/skills).

## Scope and accuracy

Content is derived from the public Radio Mast documentation at
<https://www.radiomast.io/docs/>, captured **2026-08-28**, and reorganised for
agent use — cross-cutting tables, failure modes, and the traps that span several
doc pages are consolidated rather than copied page by page.

Two places where the upstream docs disagree with themselves are flagged inline
rather than silently resolved:

- **Silence detector defaults** — the monitoring docs describe −40 dB RMS over 10
  consecutive seconds; the API stream object reports `-60` / `15`. The skills
  advise reading the values off the stream object.
- **Server locations** — the ingest server list has seven regions while listener
  edge locations additionally include Sydney. Sydney is not a documented ingest
  endpoint.

API details, pricing, and server lists change. Verify anything load-bearing
against the [live documentation](https://www.radiomast.io/docs/).

## Disclaimer

Unofficial and not affiliated with, endorsed by, or maintained by Radio Mast, Inc.
"Radio Mast" and "Rocket Broadcaster" are the property of their respective owners.

## License

[MIT](LICENSE) for the skill files themselves. The underlying documentation
content belongs to Radio Mast, Inc.
