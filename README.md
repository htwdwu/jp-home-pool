# jp-home-pool

Japan residential-exit node pool for Mihomo (Clash), generated from the
public [VPN Gate](https://www.vpngate.net/) volunteer list and refreshed
automatically every 3 hours by GitHub Actions.

- Subscription file: `jp.yaml` (JP only, TCP nodes only, top 12)
- Raw: `https://raw.githubusercontent.com/htwdwu/jp-home-pool/main/jp.yaml`
- CDN mirror: `https://cdn.jsdelivr.net/gh/htwdwu/jp-home-pool@main/jp.yaml`

Notes:

- Client kernel must be Mihomo >= 1.19.34 (older kernels do not support
  OpenVPN outbounds). FlClash (latest) or Clash Verge Rev with a current
  kernel work.
- Volunteer nodes come and go; the pool relies on redundancy plus the
  built-in url-test group. A single node is never guaranteed.
- These are strangers' home connections. Do not use this exit for
  important accounts, passwords, or payments.
- Generation script vendored from
  [erick-hj010/vpngate-auto-sub](https://github.com/erick-hj010/vpngate-auto-sub)
  (MIT, see `LICENSE`), pinned at upstream commit
  `32099b1dc2ddf9f227c5c6f16af9428885c9b6ba`, file SHA-256
  `f8e71c6bad9611bf5290b905910b89e079c200dd2152ba969c69d3741fc20933`.
  IP reputation ranking uses ip-api.com (proxy/hosting flags).
