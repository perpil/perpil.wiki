
# Background

A terrorist has wired a bomb to your bus.  You can't slow down below 50 mph or it will blow up.  You have 60 minutes to diffuse the bomb.  All you have is the website below and some broken speedrun blocks.

# The Website
```
#link
https://www.daerty.com/
```

# Challenge 1
```
#!lambda {functionName:'EscapeRoom'}
// TODO build json body
{
"date":"${dayjs().toISOString()}"
}
```

# Challenge 2
```
#DDBItem {tableName:''}
// TODO user prompt for partitionKey
```

# Challenge 3
```
#CWLInsights
// TODO prompt user for id
filter strcontains(@message,'')
```

# Challenge 4
```
#copy.withCreds
// TODO Use aws s3 cp to get the file
```

```
#srConfig
{
  role: 'speedrun-escape',
  services: {
     EscapeRoom: {
        regions: {
          'us-west-2': { account: '361769586799'}
        }
     }
  }
}
```