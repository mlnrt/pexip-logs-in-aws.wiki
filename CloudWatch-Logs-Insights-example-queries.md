Here are some examples of CloudWatch Logs Insights queries.

# Queries on the support logs
## Troubleshooting Queries
#### List Call IDs
`fields log_message.Call_id as ListOfCallIDs
| stats count(ListOfCallIDs) as NumberOfLogMessages by ListOfCallIDs
| filter ListOfCallIDs like ''
| sort originating_date, originating_time desc`

Originally I just wanted the list of unique Call IDs values during the chosen period. But I couldn't find any 'group by' function. The only work around I found is to use the `stats` command, counting the number of log messages with the same Call ID and aggregate it by Call ID.

This query lists all the Call IDs (during the period selected in the CloudWatch Logs Insights interface) and count the number of log messages which contain that call ID, sorted by date and time.

Normally `filter ListOfCallIDs like ''` is checking that the ListOfCallIDs has content. This is done to eliminate the row which shows the count of log messages without a "log_message.Call_id" field. According to the documentation, `filter not isempty(ListOfCallIDs)` should work but it doesn't and I haven't found why yet.
## Analytics Queries
####  Count the number of support log messages per day with a log level of "ERROR"
`stats count(name) as NumberOfErrorLevelLogs by bin(1d) as Date
| filter level like 'ERROR'`
####  Count the number of conferences per day
`stats count_distinct(log_message.Conference_ID) as NumberOfConferences by bin(1d) as Date
| filter name like 'administrator.conference'`

