Expectation
-----------

A firewall `drop:flow` rule (sid:300) denies `GET /alpha` in an HTTP flow
carried in GRE. The drops should be counted as firewall drops, as they are
for the same flow without GRE: `firewall.blocked` 7, `ips.blocked` 0,
`firewall.drop_reason.rules` 1, `firewall.drop_reason.flow_drop` 6.

Current status on main: `firewall.blocked` 0, `ips.blocked` 7,
`ips.drop_reason.tunnel_packet_drop` 7. The stats run on the tunnel root,
whose drop reason is `PKT_DROP_REASON_INNER_PACKET`, so `VerdictByFirewall`
returns false. `firewall.accepted` is 10 instead of 3. This test fails.

Pcap
----

Reuses ruletype-firewall-bypass-gre-stats/input.pcap (no bypass involved).

Ticket
------

Related to https://redmine.openinfosecfoundation.org/issues/7216.
