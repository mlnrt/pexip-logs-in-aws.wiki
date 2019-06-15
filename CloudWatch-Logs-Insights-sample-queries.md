Here are some examples of CloudWatch Logs Insights queries.
# CloudWatch Logs Insights documentation
* CloudWatch Logs Insights announcement on AWS blog explaining the basics: [New – Amazon CloudWatch Logs Insights – Fast, Interactive Log Analytics](https://aws.amazon.com/blogs/aws/new-amazon-cloudwatch-logs-insights-fast-interactive-log-analytics/)
* CloudWatch Logs Insights full documentation: [Analyze Log Data with CloudWatch Logs Insights](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/AnalyzingLogData.html)

# Queries on the support logs
## Troubleshooting Queries
#### List all the log messages for a particular Call_id
`fields @message
| filter log_message.Call_id like '111a7a0d-33ff-49f2-870d-12bb69ac3c5b' or log_message.Uuid like '111a7a0d-33ff-49f2-870d-12bb69ac3c5b'| sort originating_date, originating_time desc`
#### Liss all communication log messages between the two parties for a particular Call
`fields log_message.Message as Message , log_message.Src_address as Src_address, log_message.Src_port as Src_port, log_message.Dst_address as Dst_address, log_message.Dst_port as Dst_port, log_message.Detail.status as Status, log_message.Detail.call_type as Call_Type, concat(log_message.Detail.sdp, log_message.Detail.result.sdp) as SDP
| filter (log_message.Detail.Call_ID like '111a7a0d-33ff-49f2-870d-12bb69ac3c5b' or log_message.Uuid like '111a7a0d-33ff-49f2-870d-12bb69ac3c5b') and (log_message.Src_address like '10.1.1.1' or log_message.Src_address like '18.10.18.24') and (log_message.Dst_address like '10.1.1.1' or log_message.Dst_address like '18.10.18.24')
| sort originating_date, originating_time desc`

For the log messages which have those nested fields inside the _Detail_ field, it will show the _status_, _call_type_ and _sdp_. Log messages which do not have these nested fields inside the _Detail_ field will have those blank

Depending on the message, the SDP will be contained either in the field _log_message.Detail.sdp_ (for messages of type _Received REST API response_) or the field _log_message.Detail.result.sdp_ (for messages of type _Sending REST API response_) but if we concatenate both into one column we can have all SDPs into the same column
`concat(log_message.Detail.sdp, log_message.Detail.result.sdp) as SDP`

![](https://github.com/mlnrt/pexip-logs-in-aws/blob/master/images/query-callid-details.jpg)
#### Extract important fields from all the log messages for SIP calls between 2 IP addresses
`fields originating_date, originating_time, log_message.Message as Message , log_message.Src_address as Src_address, log_message.Src_port as Src_port, log_message.Dst_address as Dst_address, log_message.Dst_port as Dst_port, log_message.Transport as Transport, log_message.Detail.0 as SIP_Header , log_message.Detail.Detail as SIP_Message_SDP 
| filter (name like 'support.sip') and (log_message.Detail.Call-ID like '33de5740-c93b-4e43-9cb6-edeb6d23654d')  and (log_message.Src_address like '10.1.1.1' or log_message.Src_address like '18.10.18.24') and (log_message.Dst_address like '10.1.1.1' or log_message.Dst_address like '18.10.18.24')
| sort originating_date, originating_time desc`

For SIP log messages, the _log_message.Detail_ field contains a list of all the lines of the SIP message:

`["SIP/2.0 200 OK","Via: SIP/2.0/TLS 10.1.1.1:5061",...]`

And for most log messages, CloudWatch Logs Insights explodes this into

`log_message.Detail.0 = "SIP/2.0 200 OK"`

`log_message.Detail.1 = "Via: SIP/2.0/TLS 10.1.1.1:5061"`

So retrieving `log_message.Detail.0` will extract give us the type of SIP message this log is about.

The problem is that it seems there is a bug (or it is a purposely built limit) as CloudWatch Logs Insights does NOT explode that list if there are too many items in it, like in SIP INVITE messages which contain the SDP. So for such logs `log_message.Detail.0` shows a blank value in that column.

![](https://github.com/mlnrt/pexip-logs-in-aws/blob/master/images/query-sip-call-details.jpg)
#### Extract Conferences' participants' information
This query lists, for each conference:
* the conference ID
* the Pexip Infinity Coneference Node the participant was connected to
* the participant Call_id
* the participant IP address
* the protocol the participant is using to connect (SIP, WebRTC, H323...)
* the participant endpoint/client information (e.g. "TANDBERG/4136 (X8.11.4)", "Mozilla/5.0 (Windows NT 10.0; Win64; x64)")

`fields log_message.Conference_ID as Conference_ID, log_message.Media_node as Conference_Node, log_message.Call_id as Participant_IP, log_message.Remote_address as Participant_IP, log_message.Protocol as Participant_Protocol, log_message.Vendor as Participant_Endpoint `
`| filter log_message.Conference_ID like '' and log_message.Call_id like ''`
`| sort originating_date, originating_time desc`

![](https://github.com/mlnrt/pexip-logs-in-aws/blob/master/images/query-conference-details.jpg)
#### List Call IDs by 1 hour periods
`fields log_message.Call_id as ListOfCallIDs
| stats count(ListOfCallIDs) as NumberOfLogMessages by bin(1h) as Hour, ListOfCallIDs
| filter ListOfCallIDs like ''
| sort Hour desc`

![](https://github.com/mlnrt/pexip-logs-in-aws/blob/master/images/query-list-call-ids.jpg)

Originally I just wanted the list of unique _Call IDs_ values during the chosen period. But I couldn't find any _group by_ function. The only work around I found is to use the `stats` command, counting the number of log messages with the same Call ID and aggregate it by Call ID.

This query lists all the Call IDs (during the period selected in the CloudWatch Logs Insights interface) and count the number of log messages which contain that call ID, sorted by date and time.

Normally `filter ListOfCallIDs like ''` is checking that the _ListOfCallIDs_ has content. This is done to eliminate the row which shows the count of log messages without a _log_message.Call_id_ field. According to the documentation, `filter not isempty(ListOfCallIDs)` should work but it doesn't and I haven't found why yet.
## Analytics Queries
####  Count the number of Support log messages per day with a log level of "ERROR"
`stats count(name) as NumberOfErrorLevelLogs by bin(1d) as Date
| filter level like 'ERROR'`

![](https://github.com/mlnrt/pexip-logs-in-aws/blob/master/images/query-count-number-log-level-error.jpg)
####  Count the number of conferences per day
`stats count_distinct(log_message.Conference_ID) as NumberOfConferences by bin(1d) as Date
| filter name like 'administrator.conference'`

![](https://github.com/mlnrt/pexip-logs-in-aws/blob/master/images/query-count-number-conferences.jpg)
