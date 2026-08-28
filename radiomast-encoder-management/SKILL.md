---
name: radiomast-encoder-management
description: "Use when working with Radio Mast Remote Encoder Management: linking a Rocket Broadcaster installation to a Radio Mast account, generating and safeguarding the Master Encoder Key, obtaining an Encoder ID, remotely starting/stopping broadcasts, viewing VU meters, metadata and stream status, and deploying stream configurations to remote encoders. Also use when a Master Encoder Key is lost, or when an encoder must be managed without VPN or port forwarding."
compatibility: "Rocket Broadcaster (Windows), any edition supporting Options → Link to Radio Mast. Verified against www.radiomast.io/docs/remote-encoder-management (captured 2026-08-28)."
---

# Remote Encoder Management

Remotely control, monitor, and configure **Rocket Broadcaster** installations from
a Radio Mast account — without being at the machine running the encoder.

Built for broadcast engineers maintaining many Rocket Broadcaster installs: it
saves middle-of-the-night trips to the studio during incidents, and removes the
phone-tag involved in reconfiguring encoders spread across a region.

## What you can do once linked

- Start and stop broadcasting remotely
- See stream status, current metadata, and a snapshot of the VU meters
- Deploy stream configurations from Radio Mast down to Rocket Broadcaster —
  including configurations for streams hosted with third parties
- Reconfigure without touching firewalls, port forwarding, or VPNs

## Security model

Commands are **encrypted with 256-bit encryption** and authenticated by a secret
key only you hold — the **Master Encoder Key**.

The consequence stated in the docs: **even Radio Mast cannot control your
installations without your authorization.**

The corollary matters more in practice: **if you lose the Master Encoder Key you
lose access to every linked Rocket Broadcaster installation and must re-link them
all.** There is no recovery path. Back it up before proceeding past the
generation step.

## Linking an encoder

### 1. Get the Encoder ID from Rocket Broadcaster

- In Rocket Broadcaster: **Options → Link to Radio Mast…**
- The unique, secret **Encoder ID** is displayed. Click **Copy to Clipboard**.
- Save it somewhere temporarily — it is needed at the last step.

### 2. Choose a station in Radio Mast

- Sign in. If there is no station yet, create one via **Radio Stations** at the
  top of the page.
- On the station page, click **Encoders** in the sidebar.
- Click **Link an Encoder**. On the first ever link, you are prompted to generate
  a Master Encoder Key first.

### 3. Generate the Master Encoder Key (first time only)

- Click the green **Generate** button. The secret key is created.
- Click **Copy to Clipboard** and **store it somewhere safe** — the docs suggest
  emailing it to yourself or saving it to a text file. A password manager is the
  better choice.
- Tick **"I have saved a copy of my Encoder Master Key in a secure place"**.
- Click **Register Encoder Master Key**.

### 4. Link

- Return to the station → **Encoders** in the sidebar → **Link an Encoder**.
- Paste the **Encoder ID** from step 1. This identifies the installation uniquely
  and securely.
- Click **Link to your Account**.

You land back on the Encoders list with the installation shown. Clicking it gives
live status, remote control, and remote deployment of a stream configuration.

## Two distinct secrets

Easy to conflate; they are not interchangeable:

| | Encoder ID | Master Encoder Key |
| --- | --- | --- |
| Where from | Rocket Broadcaster (Options → Link to Radio Mast…) | Generated in Radio Mast, once per account |
| Identifies | One specific installation | Your authority to command any of them |
| Scope | Per encoder | Per account |
| If lost | Re-read it from that encoder | **All linked encoders must be re-linked** |

## Related

Rocket Broadcaster's own configuration for connecting to a Radio Mast stream —
credentials, codecs, the two capture channels, 24/7 best practices — is covered in
the `radiomast-streaming` skill, `references/encoder-guides.md`.

Rocket Broadcaster **Pro** additionally supplies Extended Metadata (Label, Year,
ISRC) captured from radio automation software, which some royalty reports require.
See that skill's `references/extended-metadata.md`.
