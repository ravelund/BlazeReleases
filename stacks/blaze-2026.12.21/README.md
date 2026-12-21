# Blaze 2026.12.21

This is the GitHub copy of the internally published Blaze 2026.12.20.01. It has the same bundles and sha256, but its own
number, because the signed links are different. BlazeOS isn't part of this copy.

**Update in this order:**
1. **BlazeManager** to 2026.12.20.07 (Updates page), then **every server's runner** (Servers page → Update all runners).
2. **The stack** (Stack page). ProxyBlaze goes Admin first, then each Edge.

## What's new since Blaze 2026.12.06.08

**Every tool is new.** Every tool gets the December security rollup: .NET 10.0.16 + Microsoft.Bcl.Cryptography 10.0.16
(CVE-2026-128145), fresh base images and PostgreSQL 17.12.

**BlazeManager 2026.12.20.07**
- Force remove of a dead server: Servers → Remove → "The server is gone".
- MCP: Add a tool (check_add_tool), update all runners, site choice instead of free text.
- The stack update check reads the servers side by side. A joining server takes its cluster's only site.
- Empty Admin networks = private networks.
- Labels: `blaze.site.cert` takes an existing certificate's name.
- **Before you update:** update every runner. Each firewall file gets "BlazeManager to the runners" (tcp/8881) once.
- The VM, BlazeSDN and Update cluster parts work only with BlazeOS servers, so they don't apply to this copy.

**ProxyBlaze 2026.12.18.05:** Edge groups, VIP liveness when an Edge leaves its group, and the Edge on Admin's server
is listed with the server's address.

**DnsBlaze 2026.12.18.01:**
- AuthBlaze sign-in works on every node, and the Cluster page works on a follower.
- `/health/leader` for pools. Switch ProxyBlaze's DnsBlaze health check to it only once every node runs this release.

**CertBlaze 2026.12.18:** key types per certificate and issuing CA, an optional post-quantum CA, and public
certificate key types and ACME profiles.

**APMBlaze 2026.12.18.01:**
- Select all respects the filters.
- The group client picker keeps its filter.

**BackupBlaze 2026.12.18.01:** agent update hardening after a security review.

**NetBlaze 2026.12.18.01:** the scriptlet editor is no longer blank when opened directly.

**AuthBlaze 2026.12.18, TowerBlaze 2026.12.18.02 (VictoriaLogs 1.56.0):** security only.

| Tool | Version | sha256 |
|---|---|---|
| AuthBlaze | 2026.12.18 | 63cf0d7b4f002077c66e012d8fdc6a380adc454f2297b98caa623c114a2e8d67 |
| CertBlaze | 2026.12.18 | 1b3b0e6c353ca844eb4226cbf5b47d259aaa2dd6786bb7ed1e6a8f45d7248b21 |
| NetBlaze | 2026.12.18.01 | 88d7e44ab6690e82daa70fb1ebc4749d0b26d2fe376e06b88d5250b9fac1c20c |
| APMBlaze | 2026.12.18.01 | 4a948108510e320d21ce84943bddf288f729e3d2055fa5749855de481ecfd4c7 |
| DnsBlaze | 2026.12.18.01 | 32f9d262030a04a9ed0b36de41aa3dc0fbd7986c89f8e41187848f81fcf38e95 |
| TowerBlaze | 2026.12.18.02 | 49bcd18ef1c7b79ab72ce3614294e70ddb6eaca8b9da008aae5f7d5e3cfe33d0 |
| ProxyBlaze | 2026.12.18.05 | 0592ae3ec3dd8f759ee2fc5f6ca681c8c143661d6b31cbab262382f65a70691d |
| BackupBlaze | 2026.12.18.01 | 0244542d5f17219be22abe581c608162c450950b825838a0c4193727a854a610 |
| BlazeManager | 2026.12.20.07 | 410f4c430092396a3152907bbc4bf5ff9ab4aebd0830bd2c1eeae5e0c8578430 |

Check the manifest with `stack-signing.pub`: `openssl dgst -sha256 -verify stack-signing.pub -signature manifest.json.sig manifest.json`.
