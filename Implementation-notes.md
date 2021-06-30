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

./dnsperf -m doh -v  -O doh-uri=https://doh.dnslify.com/dns-query? -s 185.235.81.1 -d queries

[...]
sockready - pipe fd: 4, timeout: 100000
ssl connect ret: 1
SSL/TLS connection is up
http2_init
http2_session_init
http2 stream init
http2 session client ret: 0
sent connection headers
send_cb - self->is_ready: 1
SSL_write - len: 24
SSL_write - written: 24
send_cb - self->is_ready: 1
SSL_write - len: 15
SSL_write - written: 15
frame_send_cb - frame type: 4
frame_send: nghttp2_settings
session_send - ret: 0
sendto - send: 28
sendto - is_ready: 1
submit_dns_query
original_dns_query: googlecom
encoding with base64 - out_len: 40
ret: 40
base64_dns_msg: AAABAAABAAAAAAAABmdvb2dsZQNjb20AAAEAAQ==
|/dns-query?dns=AAABAAABAAAAAAAABmdvb2dsZQNjb20AAAEAAQ==|
:method: |GET|
:scheme: |https|
:authority: |doh.dnslify.com|
:path: |/dns-query?dns=AAABAAABAAAAAAAABmdvb2dsZQNjb20AAAEAAQ==|
accept: |application/dns-message|
user-agent: |nghttp2-dnsperf/1.36.0|
_submit - stream_id: 1
send_cb - self->is_ready: 1
SSL_write - len: 107
SSL_write - written: 107
frame_send_cb - frame type: 1
headers cat: 0
:method: GET
:scheme: https
:authority: doh.dnslify.com
:path: /dns-query?dns=AAABAAABAAAAAAAABmdvb2dsZQNjb20AAAEAAQ==
accept: application/dns-message
user-agent: nghttp2-dnsperf/1.36.0
sockready - pipe fd: 4, timeout: 100000
sendto - send: 33
sendto - is_ready: 1
submit_dns_query
original_dns_query: wwwexamplecom
encoding with base64 - out_len: 44
ret: 44
base64_dns_msg: AAEBAAABAAAAAAAAA3d3dwdleGFtcGxlA2NvbQAAAQAB
|/dns-query?dns=AAEBAAABAAAAAAAAA3d3dwdleGFtcGxlA2NvbQAAAQAB|
:method: |GET|
:scheme: |https|
:authority: |doh.dnslify.com|
:path: |/dns-query?dns=AAEBAAABAAAAAAAAA3d3dwdleGFtcGxlA2NvbQAAAQAB|
accept: |application/dns-message|
user-agent: |nghttp2-dnsperf/1.36.0|
_submit - stream_id: 3
sockready - pipe fd: 4, timeout: 100000
recv - bytes read: 150
frame_recv_cb
frame_recv_cb
header_cb - type: 1
header_cb - type: 1
header_cb - type: 1
header_cb - type: 1
header_cb - type: 1
frame_recv_cb
data_chunk_recv_cb
data_chunk length: 42

found an invalid character in header value

response: found an invalid character in header value
frame_recv_cb
END_STREAM
close_cb - stream_id: 1
http2 session closed - stream_id: 1, error_code: 0
nghttp2_mem_recv - ret: 4096
send_cb - self->is_ready: 1
SSL_write - len: 17
SSL_write - written: 17
frame_send_cb - frame type: 7
: GOAWAY

close_cb - stream_id: 3
http2 session closed - stream_id: 3, error_code: 7
Warning: received a response with an unexpected (maybe timed out) id: 64732
> T google.com A
> T www.example.com A
[Status] Testing complete (end of file)

Statistics:

  Queries sent:         2
  Queries completed:    0 (0.00%)
  Queries lost:         2 (100.00%)

  Response codes:       
  Average packet size:  request 30, response 0
  Run time (s):         0.599988
  Queries per second:   0.000000

  Average Latency (s):  0.000000 (min 0.000000, max 0.000000)

Connection Statistics:

  Reconnections:        0

  Average Latency (s):  0.307821 (min 0.307821, max 0.307821)

```



```