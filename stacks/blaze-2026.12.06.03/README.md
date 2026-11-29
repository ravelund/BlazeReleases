# Blaze 2026.12.06.03

**Every tool rebuilt with the monthly security fixes, BackupBlaze's first release, and BlazeManager 2026.11.28.95.**
This is the GitHub copy of the internally published Blaze 2026.12.06.02 (same bundles and sha256; its own number because the signed links differ). BlazeOS isn't part of this copy.

What's new since Blaze 2026.12.02:
- **Every tool rebuilt** on fresh base images with the newest Debian/Ubuntu/Alpine fixes, and the installer `--json` fix in all of them (one result object, exit 0, also after long upgrades).
- **ProxyBlaze 2026.11.28.03**: health checks with a query (`/healthz?x=1`) work (before, they never passed); VIP listeners on 80/443 next to the stack's own listeners; the managed-site guard and named certificates for label sites; PostgreSQL pinned by digest.
- **DnsBlaze 2026.11.28.01**: token self-management (read and revoke the caller's own token).
- **BackupBlaze 2026.11.28.03, first release**: backups of VMs, app volumes and the Blaze tools' own data into one encrypted repository on a NAS share; restore as a copy or in place; single-file restore; MCP check/propose. Optional: Add a tool → BackupBlaze.
- **BlazeManager 2026.11.28.95**: one run at a time everywhere (buttons, API, MCP), uploads up to 32 GB, Problems grouping and "Acknowledge all like this", the finished-run strip, BackupBlaze as a stack member, and for BlazeOS servers: Edge legs, anycast VIPs on every ProxyBlaze Edge, the deploy gate.

| Tool | Version | sha256 |
|---|---|---|
| AuthBlaze | 2026.11.28 | 29c85d956fbfb1001797daa709def6fa772749cc8538578875e49a7af69ea3e6 |
| CertBlaze | 2026.11.28 | efec9e3baf8d6aae0ad7b9d6a28b91d830f09fa6d92ab0f42a24841e56fcfed7 |
| NetBlaze | 2026.11.28 | 6dab5ea83aef17c388b1b8bf3fab3aa100d3be765abca03e5a03aae90454c39a |
| APMBlaze | 2026.11.28.01 | 5721baabdf7cf42c6e72266ccac5ebba1cc9b7efd4c9b8b9b28e7b89a06f9537 |
| DnsBlaze | 2026.11.28.01 | 225a14724809083d1f8e427efc104340136236f56e9de5f892f01c9eb62fe0e1 |
| TowerBlaze | 2026.11.28.01 | 9dfc1966511181e13fbc55a043e3014694bb03b8e77dd087cf7f0abbac75e5ed |
| ProxyBlaze | 2026.11.28.03 | a41517385ebd735a193eb41e79f3dba47c153f021bbed0e5357847d3453e91ed |
| BackupBlaze | 2026.11.28.03 (new) | a39bdb8d583ec879b336cfa84ae9645ebdb7c145b37152801116d9c69b9d5dae |

BlazeManager: **2026.11.28.95** (6a30662ec29fa6331b86165110ebe7ba9c1c973c8e8d6cf1549b03ae2bad5165). Every bundle and its .sha256 is on this release (`v2026.12.06.03`).

## How to update (from Blaze 2026.12.02)
1. **Update BlazeManager first** (Updates page) to 2026.11.28.95, then **Update the runner** on each server.
2. **Stack page → Update the whole stack to Blaze 2026.12.06.03**: the seven tools one at a time; databases are kept.
3. BackupBlaze is optional: **Add a tool → BackupBlaze**.

## Known issues
- BackupBlaze: a VM backup right after the VM moved can fail for up to 15 minutes; refresh both hosts or wait. Agents don't update from the server: run a fresh join line per host. Copy `/opt/backupblaze/secrets/master.key` off the server right after the install.
- BlazeOS servers only: changing the vxNetworks of an app that ProxyBlaze already reaches by its vx address takes it offline until the next successful deploy (Publish BlazeSDN first, then save and deploy right after). A router border that is also an Edge of an anycast VIP keeps the traffic entering through it. The Add-an-anycast-VIP dialog offers only the default Edge group until a VIP of another group exists.
- An approved MCP change can still be saving when the answer says "Approved" (~25 s for slow BlazeSDN saves): wait for get_request before publishing.
- DnsBlaze's PowerDNS images carry Debian findings that Debian hasn't fixed yet (none fixable today).
