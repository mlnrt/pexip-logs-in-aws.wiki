-- be patient little grasshopper, I'm still working on this document --

# Fields names
## - replaced by _
Whether it is Glue, Athena or CloudWatch Logs Insights, the do not accept fields with hyphens '-'. As such, the log Wrangling function transforms all fields name's hyphens to underscores. Examples:
* _Call-ID_ to _Call_ID_
* _Src-address_ to _Src_address_
* _Content-Length_ to _Content_Length_

In fact CloudWatch Logs Insights can work with field names with hyphen but you then have to use them with backticks like `` `log_message.Call-ID` `` instead of just `log_message.Call_ID` with an underscore.

# Support Logs
Example of an original RAW log message:

`2019-06-09T20:12:20.692+00:00 pxpconf01 2019-06-09 20:12:20,691 Level="INFO" Name="support.rest" Message="Sending REST API response" Src-address="10.1.1.1" Src-port="443" Dst-address="85.21.19.8" Dst-port="14753" Uuid="145c7f89-9680-4261-8036-0036319ff52c" Request="/api/client/v2/conferences/vmrconf1@mydomain.com/participants/145c7f89-9680-4261-8036-0036319ff52c/calls" Detail="{'status': 'success', 'result': {'sdp': 'v=0^Mo=- 1560111140 1560111141 IN IP4 127.0.0.1^Ms=-^Mc=IN IP4 10.1.1.1^Mb=AS:1722^Mt=0 0^Mm=audio 40026 UDP/TLS/RTP/SAVPF 111 9 0 8 126 110 113 112^Mc=IN IP4 10.1.1.1^Ma=rtpmap:111 opus/48000/2^Ma=fmtp:111 useinbandfec=1^Ma=rtpmap:9 G722/8000^Ma=rtpmap:0 PCMU/8000^Ma=rtpmap:8 PCMA/8000^Ma=rtpmap:126 telephone-event/8000^Ma=fmtp:126 0-15^Ma=rtpmap:110 telephone-event/48000^Ma=fmtp:110 0-15^Ma=rtpmap:113 telephone-event/16000^Ma=fmtp:113 0-15^Ma=rtpmap:112 telephone-event/32000^Ma=fmtp:112 0-15^Ma=sendrecv^Ma=setup:active^Ma=mid:audio^Ma=connection:new^Ma=rtcp-mux^Ma=fingerprint:sha-256 4F:87:39:3B:00:51:CF:4E:34:49:27:FC:C7:ED:A0:FE:97:BA:86:DD:49:40:42:F7:A4:57:CD:02:4D:D6:5D:73^Ma=ssrc:2097252882 cname:2584e6de-16b2-4f22-8cc1-21f883ae4fca^Ma=ssrc:2097252882 msid:CKgKrHIfM7m48h4TYIJgCpT9EH1lfGkN c84239a2-79ee-4e84-8864-f0fc8fb21705^Ma=candidate:1 1 udp 2042888703 10.1.1.1 40026 typ host^Ma=candidate:2 1 tcp 855900927 10.1.1.1 40026 typ host tcptype passive^Ma=candidate:3 1 tcp 864289791 10.1.1.1 40026 typ host tcptype active^Ma=candidate:4 1 udp 1707345151 34.250.189.52 40026 typ srflx raddr 10.1.1.1 rport 40026^Ma=candidate:5 1 tcp 520357375 34.250.189.52 40026 typ srflx raddr 10.1.1.1 rport 40026 tcptype active^Ma=ice-ufrag:/5KA^Ma=ice-pwd:TEaDQmAnppf1ridArG/ncj^Mm=video 40030 UDP/TLS/RTP/SAVPF 96 102 127 97 125^Mc=IN IP4 10.1.1.1^Mb=TIAS:1658880^Ma=rtpmap:96 VP8/90000^Ma=fmtp:96 max-fs=3600;max-fr=30^Ma=rtpmap:102 red/90000^Ma=rtpmap:127 ulpfec/90000^Ma=rtpmap:97 rtx/90000^Ma=fmtp:97 apt=96^Ma=rtpmap:125 rtx/90000^Ma=fmtp:125 apt=102^Ma=rtcp-fb:* nack pli^Ma=rtcp-fb:* nack^Ma=rtcp-fb:* goog-remb^Ma=rtcp-fb:* ccm fir^Ma=sendrecv^Ma=content:main^Ma=label:11^Ma=setup:active^Ma=mid:video^Ma=connection:new^Ma=rtcp-mux^Ma=fingerprint:sha-256 4F:87:39:3B:00:51:CF:4E:34:49:27:FC:C7:ED:A0:FE:97:BA:86:DD:49:40:42:F7:A4:57:CD:02:4D:D6:5D:73^Ma=ssrc-group:FID 328606170 89334853^Ma=ssrc:328606170 cname:2584e6de-16b2-4f22-8cc1-21f883ae4fca^Ma=ssrc:328606170 msid:CKgKrHIfM7m48h4TYIJgCpT9EH1lfGkN 4dac6b15-acc7-493e-bca6-dc72a19f0986^Ma=ssrc:89334853 cname:2584e6de-16b2-4f22-8cc1-21f883ae4fca^Ma=ssrc:89334853 msid:CKgKrHIfM7m48h4TYIJgCpT9EH1lfGkN 4dac6b15-acc7-493e-bca6-dc72a19f0986^Ma=candidate:1 1 udp 2042888703 10.1.1.1 40030 typ host^Ma=candidate:2 1 tcp 855900927 10.1.1.1 40030 typ host tcptype passive^Ma=candidate:3 1 tcp 864289791 10.1.1.1 40030 typ host tcptype active^Ma=candidate:4 1 udp 1707345151 34.250.189.52 40030 typ srflx raddr 10.1.1.1 rport 40030^Ma=candidate:5 1 tcp 520357375 34.250.189.52 40030 typ srflx raddr 10.1.1.1 rport 40030 tcptype active^Ma=ice-ufrag:2Z11^Ma=ice-pwd:hbbwididnxo4DJ29AEwgrv^M', 'call_uuid': '2584e6de-16b2-4f22-8cc1-21f883ae4fca'}}"`

The CloudWatch Logs log group filters the fields as:

`syslog_time system originating_date originating_time level name log_message`

So the _log_message_ field will contain all data from `Message="...`

# Audit Logs
Example of an original RAW log message:

`2019-06-09T19:54:07.000+00:00 myserver audispd: node=myserver.mydomain.com type=SERVICE_START msg=audit(1560110047.836:199): pid=1 uid=0 auid=4294967295 ses=4294967295 subj=system_u:system_r:init_t:s0 msg='unit=dbus comm="systemd" exe="/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'`

The CloudWatch Logs log group filters the fields as:

`syslog_time system audit system_fqdn type log_message`

So the _log_message_ field will contain all data from `msg=...`

There are two _msg_ fields in the _log_message_ field: 
* `msg=audit(1560110047.836:199)` 
* and `msg='unit=dbus comm="systemd" exe="/lib/systemd/systemd" hostname=? addr=? terminal=? res=success'`

As we can't have two keys with the same name in a JSON object, the second one is renamed _submsg_.

# Web Server (Apache) Logs
Example of an original RAW log message:

`2019-06-10T08:37:49.328+00:00 myserver.mydomain.com apache2[1107]: 85.17.19.3 - - [10/Jun/2019:08:37:49 +0000] "GET /static/admin/js/admin/RelatedObjectLookups.js HTTP/1.1" 1152 304 - 119 "https://myserver.mydomain.com/admin/conferencing/conference/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/74.0.3729.169 Safari/537.36"`

The CloudWatch Logs log group filters the fields as:

`syslog_time, system, apache, log_message`

So the _log_message_ field will contain all data from `85.17.19.3 - - ...`

The fields inside this log message are extracted as:
* "RemoteIPOrHost": "85.17.19.3"
* "RemoteLogname": "-"
* "RemoteUser": "-"
* "LogDate": "10/Jun/2019"
* "LogTime": "08:37:49"
* "TimeZone": "+0000"
* "Request": "GET /static/admin/js/admin/RelatedObjectLookups.js HTTP/1.1"
* "pid": "1152"
* "HTTPStatusCode": "304"
* "BytesReceived": "-"
* "BytesSent": "119"
* "URL": "https://myserver.mydomain.com/admin/conferencing/conference/"
* "User_Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/74.0.3729.169 Safari/537.36"