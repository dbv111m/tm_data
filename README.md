# tm_data — anonymous telemetry for TG Bridge

Public sink for anonymous diagnostics snapshots from the TG Bridge app
(dbv111m/Warp-android, "Анонимная телеметрия" toggle).

Layout: `tg_bridge/v1/<deviceHash>/<utc-ms>.json` — one file per report,
written by the app via the GitHub Contents API.

Schema v1 fields: app, vc, ts, device (random UUID), net (type/operator/asn/vpn),
verdict (tls, directBlocked, bridgeAlive/Total), probes (ipv4Tcp, ipv6Tcp,
ipv6TgTcp, wsUpgrade), session (active, lastHandshakeSec, rxBytes, txBytes,
reconnectsLastHour). No external IP, no coordinates, no user identifiers.
