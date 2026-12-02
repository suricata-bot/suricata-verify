Expectation
-----------

Two pipelined HTTP requests in a single TCP segment on flow 40001:
`GET /one` (Host a.example) and `GET /two` (Host bypass.example). The firewall
rule sid:103 accepts and bypasses the flow on tx2 at `http1:request_headers`.

`DetectRunTx` evaluates tx by tx, so the TD rule sid:900 on tx1 runs (and sets
a hostbit) before the firewall rule on tx2 bypasses the flow. Its alert is
discarded in `PacketAlertFinalize`, but the hostbit stays: probe sid:901 on the
second flow (40002, `GET /beta`) sees it.

Under the firewall design premise (TD doesn't see what the firewall bypasses),
sid:901 must not alert. Current status on the #8459 branch: sid:901 alerts,
so this test fails. This is the same class of issue as
https://redmine.openinfosecfoundation.org/issues/9505 (app:td on an earlier tx
in the same packet).

Pcap
----

Crafted with scapy, see ../ruletype-firewall-bypass-icmp-error-related-flow/craft-pcap.py.

Ticket
------

Related to https://redmine.openinfosecfoundation.org/issues/8459 and
https://redmine.openinfosecfoundation.org/issues/9505.
