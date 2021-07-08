Basic tests covering Cloudflare, Google, DNSlify DoH endpoints.

It will require more testing against different implementations to confirm wide support of DoH implementations.

To investigate:

- Google DoH - occasionally returning:

```sh
DNS Performance Testing Tool
Version 2.6.0

[Status] Command line: dnsperf -m doh -q 10 -l 30 -t 5 -O doh-uri=https://dns.google/dns-query? -s dns.google -d queries
[Status] Sending queries (to 8.8.8.8:443)
[Status] Started at: Thu Jul  8 17:02:40 2021
[Status] Stopping after 30.000000 seconds
Warning: received a response with an unexpected (maybe timed out) id: 0
Error: failed to receive packet: Success
```

Cloudflare:

```sh

Doing GET:

DNS Performance Testing Tool
Version 2.6.0

[Status] Command line: dnsperf -m doh -q 10 -l 30 -t 5 -O doh-uri=https://dns.cloudflare.com/dns-query? -s dns.cloudflare.com -d queries
[Status] Sending queries (to 104.16.133.229:443)
[Status] Started at: Thu Jul  8 15:54:42 2021
[Status] Stopping after 30.000000 seconds
[Status] Testing complete (time limit)

Statistics:

  Queries sent:         148
  Queries completed:    148 (100.00%)
  Queries lost:         0 (0.00%)

  Response codes:       NOERROR 111 (75.00%), NXDOMAIN 37 (25.00%)
  Average packet size:  request 33, response 65
  Run time (s):         30.000018
  Queries per second:   4.933330

  Average Latency (s):  0.100110 (min 0.093617, max 0.150464)
  Latency StdDev (s):   0.005917

Connection Statistics:

  Reconnections:        147

  Average Latency (s):  0.101947 (min 0.091312, max 0.150472)
  Latency StdDev (s):   0.009161
```

Google:

```sh

Doing GET:

DNS Performance Testing Tool
Version 2.6.0

[Status] Command line: dnsperf -m doh -q 10 -l 30 -t 5 -O doh-uri=https://dns.google/dns-query? -s dns.google -d queries
[Status] Sending queries (to 8.8.8.8:443)
[Status] Started at: Thu Jul  8 16:52:22 2021
[Status] Stopping after 30.000000 seconds
[Status] Testing complete (time limit)

Statistics:

  Queries sent:         149
  Queries completed:    149 (100.00%)
  Queries lost:         0 (0.00%)

  Response codes:       NOERROR 112 (75.17%), NXDOMAIN 37 (24.83%)
  Average packet size:  request 33, response 64
  Run time (s):         30.044311
  Queries per second:   4.959342

  Average Latency (s):  0.100357 (min 0.096377, max 0.188675)
  Latency StdDev (s):   0.007455

Connection Statistics:

  Reconnections:        148

  Average Latency (s):  0.100593 (min 0.089813, max 0.148259)
  Latency StdDev (s):   0.005280

```

DNSLify:

```sh

Doing GET:

DNS Performance Testing Tool
Version 2.6.0

[Status] Command line: dnsperf -m doh -q 10 -l 30 -t 5 -O doh-uri=https://doh.dnslify.com/dns-query? -s 185.235.81.1 -d queries
[Status] Sending queries (to 185.235.81.1:443)
[Status] Started at: Thu Jul  8 15:58:33 2021
[Status] Stopping after 30.000000 seconds
Warning: received a response with an unexpected (maybe timed out) id: 512
Warning: received a response with an unexpected (maybe timed out) id: 768
[Timeout] Query timed out: msg id 2
[Timeout] Query timed out: msg id 3
[Status] Testing complete (time limit)

Statistics:

  Queries sent:         141
  Queries completed:    139 (98.58%)
  Queries lost:         2 (1.42%)

  Response codes:       NOERROR 105 (75.54%), NXDOMAIN 34 (24.46%)
  Average packet size:  request 33, response 64
  Run time (s):         30.087590
  Queries per second:   4.619845

  Average Latency (s):  0.105070 (min 0.096558, max 0.351728)
  Latency StdDev (s):   0.028839

Connection Statistics:

  Reconnections:        139

  Average Latency (s):  0.107741 (min 0.090501, max 0.401568)
  Latency StdDev (s):   0.035572


```