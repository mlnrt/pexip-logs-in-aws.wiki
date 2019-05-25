Here are some examples of CloudWatch Logs Insights queries.

# Queries on the support logs
####  Count the number of support log messages per day with a log level of "ERROR"
`stats count(name) as NumberOfErrorLevelLogs by bin(1d) as Date
| filter level like 'ERROR'`
####  Count the number of conferences per day
`stats count_distinct(log_message.Conference_ID) as NumberOfConferences by bin(1d) as Date
| filter name like 'administrator.conference'`

