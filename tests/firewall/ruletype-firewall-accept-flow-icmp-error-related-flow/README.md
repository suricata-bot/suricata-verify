Expectation
-----------

Same scenario as ruletype-firewall-bypass-icmp-error-related-flow, without
`bypass`: an `accept:flow` firewall rule (sid:1) on `icmp:all` matches an ICMP
destination-unreachable error whose embedded tuple belongs to an existing TCP
flow.

The `accept:flow` must not land on the TCP flow. The later `GET /evil`
(pcap_cnt 9) must still be denied by the firewall `drop:flow` rule sid:300.

Current status on main: `FLOW_ACTION_ACCEPT` is set on the TCP flow, so
`SkipFwRules` skips all later firewall rules for it. sid:300 never fires and
`GET /evil` is only seen by the TD rule sid:900. This test fails.

Pcap
----

Reuses ruletype-firewall-bypass-icmp-error-related-flow/input.pcap.
