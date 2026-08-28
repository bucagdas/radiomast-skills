---
name: radiomast-user-management
description: "Use when sharing access to Radio Mast radio stations: inviting individual collaborators by email, creating and managing Teams, granting or auditing team access to a station, what the Collaborator role can and cannot do, how collaborators' Alert Policies interact with shared stations, and how Listener Capacity Pools are implicitly shared within a station. Also use when a collaborator cannot change listener capacity, or when unexpected downtime alerts arrive for someone else's station."
compatibility: "Radio Mast dashboard; no per-user charge. Verified against www.radiomast.io/docs/user-management (captured 2026-08-28)."
---

# User Management

Share access to radio stations without sharing passwords. Each collaborator holds
their own Radio Mast account, and **there is no per-user charge**.

Typical cases from the docs: IT staff and agencies delegating access to local
station staff so they can view reports or monitoring, and terrestrial stations
inviting a broadcast engineer to help manage streaming.

**Access and permissions are scoped by station.**

## Sharing a station

Log in → click the station name → **Settings** in the sidebar → scroll to
**Manage Access**.

- **An individual:** enter their email address and click **Invite**. They receive
  an invitation email with a link they must click to accept.
- **A team:** choose the Team and click **Grant Team Access**.

## The Collaborator role

Both individual collaborators and teams are assigned the role **Collaborator**.

**Can** view and modify station settings, including Streams, Analytics,
Monitoring, Transcoders, and Remote Encoders.

**Cannot:**

- Invite other collaborators or teams
- Change the Listener Pool assigned to the station — i.e. **collaborators cannot
  change a stream's listener capacity**
- Delete the station

There is a single role; the permission set is not customisable. Anything a
collaborator must not touch has to stay off their stations rather than be
restricted within one.

## Teams

Teams make delegation and revocation manageable at scale — invite a colleague once
to a team, then grant that whole team access to stations.

**Create:** click **Account** (top-right) → **Teams** → **Create a Team**, then
follow the prompts. Invite colleagues by entering an email address and clicking
**Invite**.

**Audit:** the Edit Team page lists which radio stations that team can access —
the quickest way to review permissions.

**Grant access to a station:** **Radio Stations** at the top → station name →
**Settings** in the sidebar → **Manage Access** → select the team →
**Grant Team Access**.

## Alerting with collaborators

Two approaches, with a real trade-off.

### 1. Alert Contacts only

Add colleagues as email Alert Contacts on your own Alert Policies, and don't share
station access at all.

- **Upside:** one person manages all alerting; station access stays closed.
- **Downside:** colleagues cannot adjust their own notification rules.

### 2. Collaborators or Teams

When a station is shared, **the collaborators' own Alert Policies apply to that
station** and can alert them on downtime.

- **Upside:** each person tunes their own policy.
- **Downside:** harder to manage as a team, since everyone owns their own settings.

### The gotcha

A policy set to **"apply to all stations" will also fire for stations shared with
you** by other people. If unwanted alerts start arriving for someone else's
station, that is why — change the policy's **Apply To** to specific stations.

**To audit what will fire:** open the station and click the **Alerting** tab in the
left sidebar. It shows your Alert Policies *and* collaborators' policies that this
station's downtime would trigger.

Alert policy mechanics: see the `radiomast-monitoring` skill,
`references/alerting.md`.

## Listener Capacity Pools and sharing

When a pool is assigned to a stream, it becomes **implicitly shared** for use on
other streams within that same station, by collaborators and teams with access.
Collaborators can create new streams using **any pool already in use within that
station** — but cannot change which pool the station is assigned.

Practical consequence for stations with many streams: **the owner should first
create an initial set of streams using each pool the team should be allowed to
use.** A pool that has never been used within the station is not available to
collaborators there, and they have no way to introduce it themselves.

Pool capacity, quality tiers, and overage billing: `radiomast-streaming` skill,
`references/listener-capacity-pools.md`.
