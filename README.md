# IPTV Rules

Public, client-neutral domain rules generated from the public
[`streamline-iptv/iptv-playlists`](https://github.com/streamline-iptv/iptv-playlists)
directory. This repository contains no private subscriptions, proxy nodes,
device addresses or policy-group names.

## Rule sets

- `IPTV-Core`: seven domains confirmed to match the current iPhone Loon runtime
  rule. This does not claim that every stream was played successfully.
- `IPTV-US`: low-conflict candidates associated with a US channel-source label.
  The label does not mean a US proxy exit is required.
- `IPTV-Global`: other low-conflict public stream-host candidates. It is not an
  instruction to use a US exit.
- `IPTV-US-Streaming`: 807 exact hostnames with a single US source-country
  label and playlist channel evidence.
- `IPTV-UK-Streaming`: 148 exact hostnames with a single UK source-country
  label and playlist channel evidence.

Multi-country hostnames remain in the private unified source with a `shared`
marker and are not assigned to either regional set. A source country label is
not a claim about server location or geographic access. Live-source evidence,
rule-match validation and playback validation are recorded separately.

The Loon files contain exact `DOMAIN` rules. The Mihomo files use classical
`payload` entries with the same exact domain set. No file selects a proxy node
or strategy group; the subscribing client decides that independently.

## Raw subscriptions

### Loon

- Core: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/loon/IPTV-Core.list
- US candidates: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/loon/IPTV-US.list
- Global candidates: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/loon/IPTV-Global.list
- US streaming: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/loon/IPTV-US-Streaming.list
- UK streaming: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/loon/IPTV-UK-Streaming.list

### Mihomo

- Core: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/mihomo/IPTV-Core.yaml
- US candidates: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/mihomo/IPTV-US.yaml
- Global candidates: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/mihomo/IPTV-Global.yaml
- US streaming: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/mihomo/IPTV-US-Streaming.yaml
- UK streaming: https://raw.githubusercontent.com/Coolpalz/IPTV-Rules/main/mihomo/IPTV-UK-Streaming.yaml

## Limitations and licensing

These are domain-identification rules derived from a public directory. They are
not playback authorization, a guarantee of stream availability, or a guarantee
of geographic access. Upstream entries and URLs can change.

Source and version metadata is recorded in `manifest.json`. The primary source
publishes its own license in its repository; the supplemental `iptv-org/iptv`
source declares Public Domain. Users remain responsible for complying with
applicable source terms and local law.
