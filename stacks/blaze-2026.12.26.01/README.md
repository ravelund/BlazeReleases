# Blaze 2026.12.26.01

This is the GitHub copy of the internally published Blaze 2026.12.26. It has the same bundles and sha256, but its own
number, because the signed links are different. BlazeOS isn't part of this copy.

**Update in this order:**
1. **BlazeManager** to 2026.12.25.06 (Updates page), then **every server's runner** (Servers page → Update all runners).
2. **The stack** (Update page). While DnsBlaze is updated, each server's DNS is silent for about 20-30 seconds. With two
   or more DnsBlaze servers the others answer.

## What's new since Blaze 2026.12.21

Every tool has a new version.

**BlazeManager 2026.12.25.06**
- API v1 with tokens: rights, VM scope, IP limit and expiry (Administration → API tokens).
- Servers → Add a node: adds the Edge, AuthBlaze or DnsBlaze node a stack member lacks.
- Runners are updated on one server first, then 4 at a time.
- A rollback names every service that isn't back on the old release.
- When an app moves, the servers' firewalls follow within seconds.
- MCP: the UI's remaining actions, each with a check and behind the approval settings. No check changes anything any
  more: checking `vm_disk_delete` deleted a Ceph disk at once (BlazeOS servers only).
- The VM, BlazeSDN and Update cluster parts work only with BlazeOS servers, so they don't apply to this copy.

**DnsBlaze 2026.12.25.04**
- Changing a record's type between CNAME and A no longer blocks the zone's other changes.
- Changing forwarders no longer restarts DNS, and forward zones keep answering while they change.
- TXT records with quotes, backslashes, `\DDD` and æøå.
- A failed upgrade puts the old version back and says so.

**AuthBlaze 2026.12.21.01:** security fixes in OpenIddict and Fido2. The .NET installer is the only installer.

**NetBlaze 2026.12.21:** search by tags, and clearing a multi-select no longer breaks the page.

**ProxyBlaze 2026.12.21.02:** the request log says why a request was refused or failed. Security rollup.

**CertBlaze 2026.12.21:** security rollup, and short key type names (`p256`, `p384`, `p521`).

**APMBlaze 2026.12.22.01:** snapshots of BlazeOS VMs through BlazeManager, next to vCenter.

**BackupBlaze 2026.12.21.03:** signed agent updates that survive a restart, and full rollback after a failed upgrade.

**TowerBlaze 2026.12.21.03:** parser packs are read before syslog is accepted, and full rollback after a failed upgrade.

## Known issue

Very large uploads (17 GB in our tests) can break off in ProxyBlaze's Edge. Try again if it does.

| Tool | Version | sha256 |
|---|---|---|
| AuthBlaze | 2026.12.21.01 | 3f2d5c509c3138d1c457dd9e84526bc8a19a86a87898ab04d6c666549bfbeffa |
| CertBlaze | 2026.12.21 | 2b44c6ce178a3a2546504e3fcc7b067d36bcc55e7743bf801b0528dd2b7978ca |
| NetBlaze | 2026.12.21 | 57783f9e372bac2ace80469281afe8bd0aa8f5f5c3a536ffb145e79e21dc9073 |
| APMBlaze | 2026.12.22.01 | 70683cac235795c71ed42082a0c4f0fa3d61af75960a56ac85c63089e206aa50 |
| DnsBlaze | 2026.12.25.04 | fdb3d4992810743cd908d77f31417e91ad7ee90d42f45e2c15a2596b6daf9cc6 |
| TowerBlaze | 2026.12.21.03 | a7341738cad8cfc9bd1e2a15be9edc8046aedb8dd1600d90e3780387bde43f47 |
| ProxyBlaze | 2026.12.21.02 | 20f8015d4cea4d000602bf0140f047d24269521f17311ad877b3be5a0a1d1dc0 |
| BackupBlaze | 2026.12.21.03 | 766f2ac7bd75953c916ca6e7dd0df5d627203ecc457fb0a6d59b0d58fbdaf4d2 |
| BlazeManager | 2026.12.25.06 | f5c2df32ead80117523f18afda4b5ad8ddb56df3db52c3d8df3a3918b59d18b0 |

Check the manifest with `stack-signing.pub`: `openssl dgst -sha256 -verify stack-signing.pub -signature manifest.json.sig manifest.json`.
