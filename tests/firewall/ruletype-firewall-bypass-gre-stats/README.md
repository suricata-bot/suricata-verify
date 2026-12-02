Expectation
-----------

A `packet:filter` firewall `accept:flow` rule with `bypass` (sid:1) bypasses an
HTTP flow carried in GRE. The stats should match the same flow without GRE:
`ips.accepted` 3, `firewall.accepted` 4, `flow_bypassed.local_pkts` 6.

Current status on the #8459 branch: `ips.accepted` 10, `firewall.accepted` 10.
`PKT_FW_BYPASSED` is set on the inner packet, but `CaptureStatsUpdate` runs on
the tunnel root, so the bypass packet is counted in `ips.accepted`. The
locally bypassed inner packets are counted again via their root packets. This
test fails.

What tunnel counters should look like in firewall mode is an open question
(https://redmine.openinfosecfoundation.org/issues/8435), so the expected
numbers here are a proposal.

Pcap
----

Crafted with scapy, see ../ruletype-firewall-bypass-icmp-error-related-flow/craft-pcap.py:
one HTTP flow 10.0.0.1:40001 -> 10.0.0.2:80, encapsulated in GRE between
192.168.0.1 and 192.168.0.2.

Ticket
------

Related to https://redmine.openinfosecfoundation.org/issues/8459.
