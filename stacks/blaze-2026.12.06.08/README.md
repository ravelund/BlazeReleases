# Blaze 2026.12.06.08

**BlazeManager 2026.12.01.01, ProxyBlaze 2026.11.30.02, BackupBlaze 2026.11.30.04 and TowerBlaze 2026.11.30.01.**

This is the GitHub copy of the internally published Blaze 2026.12.06.07. The bundles and sha256 are the same; it has its own number because the signed links differ. BlazeOS isn't part of this copy.

What's new since Blaze 2026.12.06.03:
- **BlazeManager 2026.12.01.01** (includes 2026.11.30.94–.96)
  - Tasks in the left menu: publishes, stack runs and deploys, with running and failed counts.
  - Ship: settings per cluster; deploys wait while a stack run is going, then run by themselves.
  - Ship → Tags: put tags on many apps at once, and rename a tag everywhere.
  - Firewall groups with AND blocks and multi-line Services, and one port format everywhere (`tcp/443`, `udp/53`).
  - Token calls to a tool with a public (e.g. Let's Encrypt) certificate are accepted. An added site follows the stack's certificate.
  - The family security review fixes.
  - For BlazeOS servers only: External VTEPs, Repair NVRAM, Served by (Edge group or anycast VIP) per Ship app, VM addresses per network card, and VM adopt reading the VM's options.
- **ProxyBlaze 2026.11.30.02**
  - A site on a VIP listener gets the VIP's address in DNS.
  - DNS is synced when the Admin starts.
  - `install.sh` run from an unpacked folder on a server that already runs ProxyBlaze refuses, and says how to upgrade in place.
- **BackupBlaze 2026.11.30.04** (includes .30.01)
  - Agents update themselves from the server, and roll back by themselves if the new one doesn't start.
  - VM backups keep the UEFI vars and TPM state, and a VM's backup follows it after a move.
  - **Restore as it was:** a deleted VM comes back with the same name, MAC and address.
  - The restore-as-copy disk name is fixed.
  - Sign-in through AuthBlaze no longer hangs.
- **TowerBlaze 2026.11.30.01**
  - The family security review fixes.
  - The flow view joins folded firewall lines (×N).

| Tool | Version | sha256 |
|---|---|---|
| AuthBlaze | 2026.11.28 | 29c85d956fbfb1001797daa709def6fa772749cc8538578875e49a7af69ea3e6 |
| CertBlaze | 2026.11.28 | efec9e3baf8d6aae0ad7b9d6a28b91d830f09fa6d92ab0f42a24841e56fcfed7 |
| NetBlaze | 2026.11.28 | 6dab5ea83aef17c388b1b8bf3fab3aa100d3be765abca03e5a03aae90454c39a |
| APMBlaze | 2026.11.28.01 | 5721baabdf7cf42c6e72266ccac5ebba1cc9b7efd4c9b8b9b28e7b89a06f9537 |
| DnsBlaze | 2026.11.28.01 | 225a14724809083d1f8e427efc104340136236f56e9de5f892f01c9eb62fe0e1 |
| TowerBlaze | **2026.11.30.01** | 99f323af9b8f58d5394e0bd47a218697bc85868db6b24bdc3b7ade2460d05353 |
| ProxyBlaze | **2026.11.30.02** | e4b0084c3271c588a945a7c68d8a8f2ceb7a02d6897e3c1b74618768b1df92a4 |
| BackupBlaze | **2026.11.30.04** | 65d7d0d510f62fb29e12b91abac39fa115b855c625bfe3ec93318ab464048cee |

BlazeManager: **2026.12.01.01** (c5c6a4d755044398383ab408824fe22b86f348cf9690320b4f79492936b67bdc). The changed bundles and their .sha256 are on this release (`v2026.12.06.08`). The unchanged ones link to `v2026.12.06.03`.

## How to update (from Blaze 2026.12.06.03)
1. **Update BlazeManager first** (Updates page) to 2026.12.01.01, then **Update the runner** on each server.
2. **Stack page → Update the whole stack to Blaze 2026.12.06.08**: TowerBlaze, ProxyBlaze and BackupBlaze. Databases are kept.
3. **BackupBlaze, once only:** on every host whose agent joined with 2026.11.28.03, unpack `agent/backupblaze-agent-*.tar.gz` from the BackupBlaze bundle and run `sudo ./install.sh` in its folder. This keeps the join and the items. From then on the agents update by themselves.

## Known issues
- An app can't reach ProxyBlaze through the main address of its own server (tenant isolation): use the site's name.
- DnsBlaze's PowerDNS images carry Debian findings that Debian hasn't fixed yet. BackupBlaze's repository and file-restore images carry upstream findings with no fix yet.
