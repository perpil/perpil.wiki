
![Fake Keanu and Sandra](https://daerty.com/assets/speedrun.png)

# Background

A terrorist has wired a bomb to your bus.  You can't slow down below 50 mph or it will blow up.  You have 60 minutes to diffuse the bomb.  All you have is [this website](https://www.daerty.com) and some broken speedrun blocks.

# Challenge 1
```
#!lambda {functionName:'EscapeRoom'}
// TODO build json body
{
  "date":"${dayjs().toISOString()}"
}
```
<details>

<summary>Hints</summary>

1. This is how you [run javascript](https://github.com/No-Backspace-Crew/Speedrun/wiki/Getting-Started#running-javascript)
2. You have access to a [few javascript helpers and libraries](https://github.com/No-Backspace-Crew/Speedrun/wiki/Using-JavaScript#functions)

</details>

# Challenge 2
```
#DDBItem {tableName:'EscapeRoom'}
// TODO user prompt for partitionKey
~~~partitionKey=Partition Key~~~
```
<details>

<summary>Hints</summary>

1. When you prompt for something you can [assign it to a variable](https://github.com/No-Backspace-Crew/Speedrun/wiki/Prompts#assigning-a-prompt-to-a-variable).

</details>

# Challenge 3

```
#CWLInsights {'logGroups':'/aws/lambda/EscapeRoom'}
// TODO prompt user for id
filter strcontains(@message,'~~~Id~~~')
```

# Challenge 4
```
#copy.withCreds {role:'speedrun-escape-cli'}
// TODO Use aws s3 cp to get the file
aws s3 cp s3://escape-room-361769586799-us-west-2/dee2ab58-4db4-45ca-8dcf-2c7beb93b79d.txt .
```

<details>

<summary>Hints</summary>

1. To get credentials in the command line, you need to install and run [`srinit`](https://github.com/No-Backspace-Crew/Speedrun/wiki/Getting-Started#install-srinit) to authenticate. If you don't have a linux/mac/WSL box, use CloudShell in a private window in a personal AWS account.

</details>

# Challenge 5
<details>

<summary>Hints</summary>

1. You can create a one-click federation link [like this](https://github.com/No-Backspace-Crew/Speedrun/wiki/Federation-Links#automatically-building-the-link)

</details>

```
#srConfig
{
  role: 'speedrun-escape-participant',
  services: {
     EscapeRoom: {
        regions: {
          'us-west-2': { account: '361769586799'}
        }
     }
  }
}
```