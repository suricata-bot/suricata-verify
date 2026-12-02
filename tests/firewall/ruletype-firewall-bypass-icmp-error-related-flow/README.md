Expectation
-----------

A firewall `accept:flow` rule with `bypass` (sid:1) on `icmp:all` matches an
ICMP destination-unreachable error. The error embeds the tuple of an existing
TCP flow, so `p->flow` on the ICMP packet is that TCP flow (see
`FlowCompareICMPv4`).

The ICMP rule must not bypass the TCP flow. The later `GET /evil` (pcap_cnt 9)
must still be denied by the firewall `drop:flow` rule sid:300.

Current status on the #8459 branch: the TCP flow is bypassed, sid:300 never
fires and the TD rule sid:900 doesn't alert either. This test fails.

Pcap
----

Crafted with scapy, `craft-pcap.py` in this directory: an HTTP/1.1 flow
10.0.0.1:40001 -> 10.0.0.2:80 with `GET /alpha`, then an ICMP type 3 code 1
from 10.0.0.2 embedding the flow's IP/TCP header (pcap_cnt 8), then
`GET /evil` on the same flow (pcap_cnt 9).

Ticket
------

Related to https://redmine.openinfosecfoundation.org/issues/8459.
