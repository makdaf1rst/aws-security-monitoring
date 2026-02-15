[README.md](https://github.com/user-attachments/files/25320596/README.md)
<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Security Monitoring System

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-monitoring)

**Author:** saqibh49@gmail.com  
**Email:** saqibh49@gmail.com

---

![Image](http://learn.nextwork.org/grateful_white_lucky_bat/uploads/aws-security-monitoring_reghtjy)

---

## Introducing Today's Project!

In this project, I will demonstrate how to securely store secrets, track who's accessing them, and get notified instantly when something suspicious happens I'm doing this project to learn how secrets are kept safe in production environments and how I might need to monitor ssecrets access in the future. 

### Tools and concepts

Services I used were CloudTrail, CloudWatch, SNS, and Alarms. Key concepts I learnt include how to set up a trail, how to set an Alarm, and how to get email notifications for specific events. 

### Project reflection

This project took me approximately 1 hour. The most challenging part was remembering CloudWatch vs CloudTrail at first, but it came to me pretty easily after switching between them a couple time. It was most rewarding to see that SNS email come through with my alarm. 

---

## Create a Secret

Secrets Manager is an AWS service that securely stores and manages sensitive information like passwords, API keys, and access credentials. You could use Secrets Manager to keep secrets out of your code, automatically rotate credentials, and securely retrieve them in your applications when needed.

To set up for my project, I created a secret called TopSecretInfo that contains a secret value called "Life is Good!"

![Image](http://learn.nextwork.org/grateful_white_lucky_bat/uploads/aws-security-monitoring_o5p6q7r8)

---

## Set Up CloudTrail

CloudTrail is is a monitoring service like an activity recorder inside AWS. It documents every action taken, like who did what, when they did it, and where they did it from. I set up a trail to monitor when someone accesses my secret. 

CloudTrail events include types like management, data, insights and network activity events. 

Management events are essentially admin actions that change the AWS resources, for example creating an EC2 instance. 

A data event is basically when data beinga added to an AWS account, like uploading a file to S3, for example. 

An insight event is the AWS AI telling you somethings wrong  It may not be suspicious activity by itself, but the way it's being done could set this off. For example, 100s of IAM users being created suddenly. 

And finally, a network activity event literally tracks network activity,  like traffic to a subnet, for example. 

### Read vs Write Activity

Read API activity involves listing or describing data, but not changing anything. Write API activity involves actually changing, deleting or adding data. For this project, we need both read and write since we'll need to list secrets, a read event, then access the actual secret info in the secret I created, a write event. 

---

## Verifying CloudTrail

I retrieved the secret in two ways: First through the admin console, just by clicking Retreive Secret Info, Second using AWS CLI with the get-secret-key command. 

To analyze my CloudTrail events, I visited the Event History tab in CloudTrail. I found lots of logs, most of them not relevant, but when I searched fo by Event Name for GetSecretValue, I found 6 logs, 2 of which are for the secret I was searching 4 and 4 logs showing all my failed attempts at accessing the secret value due to typos. This tells me that CloudTrail keeps track basically everything, from clicks, to data changes, to admin events like accessing a secret value, even failed attempts. 

![Image](http://learn.nextwork.org/grateful_white_lucky_bat/uploads/aws-security-monitoring_s8t9u0v1)

---

## CloudWatch Metrics

CloudWatch Logs is a service that helps bring together logs from different AWS services, like CloudTrail, for visibility, troubleshooting, and analysis. 

It's important for monitoring because once logs are in CloudWatch, its possible to create alerts based on specific patterns (such as someone accessing a secret), visualize trends, or trigger automated responses

CloudTrail's Event History is useful for quick investigations on recent events, while CloudWatch Logs are better for in-dept investigations, due to it's advanced filtering capabilities, storing logs longterm, and setting up alerts and automations for when specific events happen. 

A CloudWatch metric is something specifc we're telling CloudWatch to look out for and keep a separate list of.  When setting up a metric, the metric value represents the number CloudWWatch should add to the existing total when the metric occurs, in our case 1, so when a secret is accessed once, it adds 1 to the total. Default value is used when there has been no activity related to the metric, in our case 0, so when nothing happens in a given time period, instead of a gap in the logs, it shows that nothing happened. 

![Image](http://learn.nextwork.org/grateful_white_lucky_bat/uploads/aws-security-monitoring_a9b0c1d2)

---

## CloudWatch Alarm

A CloudWatch alarm is basically a monitoring tool in AWS that watches a metric and alerts you (or takes action) when something goes above or below a level you set. I set my CloudWatch alarm threshold to one, so the alarm will trigger when my secret is accessed 1 time or more in a five minute span.

I created an SNS topic along the way. An SNS topic is essentially the channel that alerts will be sent to when my CloudWatch Alarm is in alarm. My SNS topic is set up to send me an email. 

AWS requires email confirmation because it needs to make sure the person receiving the notifications actually agreed to subscribe. This helps prevent spam, accidental subscriptions, or someone signing up another person’s email without permission.

![Image](http://learn.nextwork.org/grateful_white_lucky_bat/uploads/aws-security-monitoring_fsdghstt)

---

## Troubleshooting Notification Errors

To test my monitoring system, I accessed my secret key using AWS CLI. The results were that the log shows in CloudWatch, but I didn't get an email notification. 

When troubleshooting the notification issues I checked if CloudTrail recorded the GetSecretValue event, CloudWatch metric filtered logs correctly, CloudWatch Alarm was triggered or if SNS wasn't delivering properly. 

I initially didn't receive an email before because my alarm's statistic was set to average instead of sum. The key solution was to change it to sum so anytime the sum of number of times my secret was accessed in a given timeframe is 1. 

---

## Success!

To validate that my alarm is working, I checked the alarm state after I looked at my secret. I received an email informing me about the event. 

![Image](http://learn.nextwork.org/grateful_white_lucky_bat/uploads/aws-security-monitoring_ageraergearge)

---

## Comparing CloudWatch with CloudTrail Notifications

---

---
