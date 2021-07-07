**DNSPerf DOH implementation notes:**

- nghttp2 as http2 support lib
- driving I/O via existing dnsperf mechanism of send/receive threads, non-blocking BSD sockets and poll()
- the TCP layer event handlers on connect (sockready) are used to initialise the http2 layer, set the http2 callbacks and 
- the TCP layer callbacks are re-provisioned to perform SSL read ops on receive and hand over to nghttp2's via nghttp2_session_mem_recv() call (https://github.com/m0rcq/dnsperf/blob/feature/doh-debug/src/net_doh.c#L796)
- the write ops are handled within the http2 callback (http2_send) which executes SSL_write to push HTTP2 frames across
- using parse_uri() implementation from nghttp2; can implement similar but out-of-scope for this project - **TBD** -> course of action
(https://github.com/m0rcq/dnsperf/blob/feature/doh-debug/src/net_doh.c#L119) (leaving it as it is)
- the dns query wire format is encoded to base64 using OpenSSL's EVP existing functionality (we use OpenSSL as dependency already) and request submitted to server side endpoint
- CLI: ./dnsperf -m doh -v  -O doh-uri=https://doh.dnslify.com/dns-query? -s 185.235.81.1 (we use -O doh-uri and -s), we can extract IP endpoint from URI to reduce duplication - feedback required on preferences - **TBD** (leaving it as it is)

Experimental branch with full debug available here: https://github.com/m0rcq/dnsperf/tree/feature/doh-debug

- it's functional DoH exchange within dnsperf performing query/response cycle
- there's small issue to chase on "found an invalid character in header value" as per below (**FIXED**)
- this will be merged with debug stripped to feature/doh branch once I have validated and verified operations (done)

Pending:

- add POST support
- propagate rcode (2xx vs 4xx status codes) back upstream - **TBD** (next phase)

Verification and test cases:

- race conditions
- TLS renegotiations affecting operations
- performance under load
- memory profiling
- performance profiling

[TBC]

```sh 
DNS Performance Testing Tool
Version 2.6.0

[Status] Command line: dnsperf -m doh -q 3 -l 10 -t 6 -O doh-uri=https://doh.dnslify.com/dns-query? -s 185.235.81.1 -d queries
[Status] Sending queries (to 185.235.81.1:443)
[Status] Started at: Wed Jul  7 22:51:25 2021
[Status] Stopping after 10.000000 seconds
[Status] Testing complete (time limit)

Statistics:

  Queries sent:         60
  Queries completed:    60 (100.00%)
  Queries lost:         0 (0.00%)

  Response codes:       NOERROR 60 (100.00%)
  Average packet size:  request 32, response 54
  Run time (s):         10.008940
  Queries per second:   5.994641

  Average Latency (s):  0.081915 (min 0.073367, max 0.148474)
  Latency StdDev (s):   0.013248

Connection Statistics:

  Reconnections:        58

  Average Latency (s):  0.084695 (min 0.077302, max 0.164721)
  Latency StdDev (s):   0.012220
```