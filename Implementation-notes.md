**DNSPerf DOH implementation notes:**

- nghttp2 as http2 support lib
- driving I/O via existing dnsperf mechanism of send/receive threads, non-blocking BSD sockets and poll()
- the TCP layer event handlers on connect (sockready) are used to initialise the http2 layer, set the http2 callbacks and 
- the TCP layer callbacks are re-provisioned to perform SSL read ops on receive and hand over to nghttp2's via nghttp2_session_mem_recv() call (https://github.com/m0rcq/dnsperf/blob/feature/doh-debug/src/net_doh.c#L796)
- the write ops are handled within the http2 callback (http2_send) which executes SSL_write to push HTTP2 frames across
- using parse_uri() implementation from nghttp2; can implement similar but out-of-scope for this project - **TBD** -> course of action
(https://github.com/m0rcq/dnsperf/blob/feature/doh-debug/src/net_doh.c#L119)
- the dns query wire format is encoded to base64 using OpenSSL's EVP existing functionality (we use OpenSSL as dependency already) and request submitted to server side endpoint
- CLI: ./dnsperf -m doh -v  -O doh-uri=https://doh.dnslify.com/dns-query? -s 185.235.81.1 (we use -O doh-uri and -s), we can extract IP endpoint from URI to reduce duplication - feedback required on preferences - **TBD**

Experimental branch with full debug available here: https://github.com/m0rcq/dnsperf/tree/feature/doh-debug

- it's functional DoH exchange within dnsperf performing query/response cycle
- there's small issue to chase on "found an invalid character in header value" as per below (**FIXED**)
- this will be merged with debug stripped to feature/doh branch once I have validated and verified operations

Pending:

- hand over URI/method information downstream
- base64 decode server response on END_STREAM and push upstream
- propagate rcode (2xx vs 4xx status codes) back upstream - **TBD** 

Verification and test cases:

- race conditions
- TLS renegotiations affecting operations
- performance under load
- memory profiling
- performance profiling

[TBC]

```sh 

using dnsperf:

[...]

content-type: application/dns-message
header_cb - type: 1, session_id: 1
cache-control: max-age=2514
header_cb - type: 1, session_id: 1
content-length: 49
frame_recv_cb - type: 1, stream_id: 1
data_chunk_recv_cb
frame_recv_cb - type: 0, stream_id: 1
DATA frame received - flags: 1
END_STREAM - copying to recvbuf

dnsmsg: ��wwwexamplecom�
                                �]��"
close_cb - stream_id: 1


```

```sh

doing test with nghttp2:

[...]

[  0.231] recv SETTINGS frame <length=0, flags=0x01, stream_id=0>
          ; ACK
          (niv=0)
[  0.231] recv (stream_id=13) :status: 200
[  0.232] recv (stream_id=13) server: h2o/dnsdist
[  0.232] recv (stream_id=13) date: Mon, 05 Jul 2021 17:01:29 GMT
[  0.232] recv (stream_id=13) comment: https://doh.dnslify.com/dns-query?
[  0.232] recv (stream_id=13) content-type: application/dns-message
[  0.232] recv (stream_id=13) cache-control: max-age=2438
[  0.232] recv (stream_id=13) content-length: 49
[  0.232] recv HEADERS frame <length=103, flags=0x04, stream_id=13>
          ; END_HEADERS
          (padlen=0)
          ; First response header
��wwwexamplecom�
                	�]��"[  0.232] recv DATA frame <length=49, flags=0x01, stream_id=13>
          ; END_STREAM
[  0.232] send GOAWAY frame <length=8, flags=0x00, stream_id=0>
          (last_stream_id=0, error_code=NO_ERROR(0x00), opaque_data(0)=[])
```