```
#copy {ignoreErrors:true}
~~~creds=Get Credentials {'default':false, type:'checkbox', suppress:true, label:'Check this if you\'ve configured <a href="https://github.com/No-Backspace-Crew/Speedrun/wiki/Creating-Speedrun-Roles">speedrun roles</a>'}~~~
aws cloudwatch get-metric-data --start-time ${dayjs('-1 month').startOf('month').toISOString()} --end-time ${dayjs('-1 month').endOf('month').toISOString()} --metric-data-queries '[
        {
            "Id": "m1",
            "MetricStat": {
                "Metric": {
                    "Namespace": "AWS/DynamoDB",
                    "MetricName": "ConsumedWriteCapacityUnits",
                    "Dimensions": [
                        {
                            "Name": "TableName",
                            "Value": "~~~ddbTableName=Dynamo Table Name {required:true}~~~"
                        }
                    ]
                },
                "Period": 300,
                "Stat": "Sum"
            },
            "ReturnData": false
        },
        {
            "Id": "m2",
            "MetricStat": {
                "Metric": {
                    "Namespace": "AWS/DynamoDB",
                    "MetricName": "ProvisionedWriteCapacityUnits",
                    "Dimensions": [
                        {
                            "Name": "TableName",
                            "Value": "${ddbTableName}"
                        }
                    ]
                },
                "Period": 300,
                "Stat": "Sum"
            },
            "ReturnData": false
        },
        {
            "Id": "avg",
            "Expression": "FILL(m1,0)/(FILL(m2,MAX(m2))*PERIOD(m2))*100",
            "Label": "${AVG}",
            "ReturnData": true
        }
]' --query "MetricDataResults[0].Label" --output text
```