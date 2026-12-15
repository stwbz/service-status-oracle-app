# ServiceStatusOracle — app

Single-file web app (no build, no CDN, mobile-first) over the live
ServiceStatusOracle Intelligent Contract on GenLayer Studio (chain 61999):
`0x193678c1e3b1107587971a19B2476982aF103AD1`.

Anyone registers a web service or API with a plain-language expectation of a
healthy response; anyone probes it; GenLayer validators fetch the URL live
and their LLMs classify it OPERATIONAL / DEGRADED / DOWN with a reason code
under consensus over a canonical `STATUS|REASON` string. A non-operational
probe opens an incident, the next operational probe resolves it, and uptime
(`get_uptime_bps`) comes from the on-chain probe record, not self-reporting.

The app shows the 2 real on-chain services (Example Domain
OPERATIONAL/SERVING_AS_EXPECTED, uptime 10000 bps; Example Missing Page
DOWN/UNREACHABLE, incident open, uptime 0 bps), the
register → probe → incident → retire lifecycle, the full method interface,
and a validated payload builder mirroring contract limits
(name 1–64, URL ≤300, expectation 10–400).

Explorer: https://explorer-studio.genlayer.com/address/0x193678c1e3b1107587971a19B2476982aF103AD1
