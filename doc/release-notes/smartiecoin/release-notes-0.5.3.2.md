Smartiecoin Core v0.5.3.2
==========================

This is a maintenance hotfix release on top of 0.5.3.1. **No consensus
changes and no P2P protocol version change** (protocol 503); the blockchain
data directory is fully compatible.

Seed nodes
----------

- The retired legacy VPS IP (`207.180.230.125`, decommissioned November 2026)
  was removed from the mainnet DNS seed list.
- Seeds now lead with the domain names `smartiecoin.com` and
  `smartiescoin.com`, followed by `explorer.smartiecoin.com` and
  `rpc.smartiecoin.com`. For P2P seeding to work, at least one of those names
  must resolve to a listening node's real public IP (a DNS-only /
  "grey cloud" record when the web service runs behind a proxy such as
  Cloudflare).

Versioning
----------

- Continues the optional fourth version component (hotfix) introduced in
  0.5.3.1, so this release is numbered `0.5.3.2` with an unchanged
  `CLIENT_VERSION` integer. Windows `VERSIONINFO` (4-component file/product
  version), the NSIS installer metadata, and the macOS bundle metadata all
  carry the full version string.

How to verify the version after installation
--------------------------------------------

    smartiecoind --version
    smartiecoin-cli --version
    smartiecoin-tx --version
    smartiecoin-util --version
    smartiecoin-wallet --version
    smartiecoin-qt --version

All must report `Smartiecoin Core version v0.5.3.2`. A running node also
reports it via RPC: `getnetworkinfo` shows `subversion`
`/Smartiecoin Core:0.5.3.2/` while the `version` integer stays `503`
(the hotfix component is deliberately outside the version integer).
