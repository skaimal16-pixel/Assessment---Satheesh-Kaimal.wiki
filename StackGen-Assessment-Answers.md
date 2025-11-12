# Task 1

```
---
description: Explain how to set up and monitor StackSync AI Connector in StackBuilder.  
title: StackSync AI Connector  
read_time: 4 min read  
customFields:
ai_index: true  
audience:   
- developer  
- DevOps  
product_version: '1.0'
---
```
***

## Overview   
StackSync AI Connector syncs config changes from appStack to Cloud2Code, which then can be monitored using StackBuilder. It is powered by async webhook trigger.

## Set Up & Usage
* Access your appStack
* Tap on Run AI Sync to start synching
* Open StackBuilder to monitor the sync details

## Troubleshooting
### Metadata Errors
In case of metadata errors, try the following fixes:  
* Verify the 'metadata.json' for errors
* Check for missing fields such as ai_index or clusters
* Provide the missing fields  
### Sync Failures
* Check for network issues
* Make sure that you're using the latest version of StackSync AI Connector
* Manually sync using the async webhook trigger

## Try It Out
```
---
Cloud2code import:
source: appstack
target: Cloud2code
---
```
#### Questions
1. Apart from the metadata missing the ai_index value and clusters, what else can cause errors?
2. Does the sync only happen when the Run AI Sync is pressed? Or does it have a mechanism to auto sync on certain intervals?
3. Does the new sync feature have an advantage on the sync time?

***

# Task 2
```
---
description: Explain how to set up and monitor StackSync AI Connector in StackBuilder.  
title: StackSync AI Connector  
read_time: 4 min read  
customFields:
ai_index: true  
audience:   
- developer  
- DevOps  
product_version: '1.0'
---
```
***

## Overview   
StackSync AI Connector is an Ai-powered integrated feature that synchronises the configuration changes that happens in appStack to Cloud2Code so that both remain up-to-date. StackSync also supports sync monitoring with the help of a tool named StackBuilder. StackBuilder helps real time monitoring so that the users can check whether that sync was proper or look for last sync details.  
## Set Up & Usage
* The first step is to Access your appStack. Use your credentials to log in to your space. 
* Tap on Run AI Sync button on your screen to start synching the data. You will be able to see the sync status once the button is tapped.
* You can monitor the sync using the StackBuilder app. The interface of the app has several options to choose your desired type of monitoring method.

## Troubleshooting
### Metadata Errors
In case of metadata errors, try the following fixes:  
* Verify the 'metadata.json' for errors
* Check for missing fields such as ai_index or clusters
* Provide the missing fields  
## Sync Failures
* Check for network issues
* Make sure that you're using the latest version of StackSync AI Connector
* Manually sync using the async webhook trigger

## Try It Out
```
---
Cloud2code import:
source: appstack
target: Cloud2code
---
```
#### Questions
1. Apart from the metadata missing the ai_index value and clusters, what else can cause errors?
2. Does the sync only happen when the Run AI Sync is pressed? Or does it have a mechanism to auto sync on certain intervals?
3. Does the new sync feature have an advantage on the sync time? 
***
# Task 3
## Question 1
```
---
description: Explain how to set up and monitor StackSync AI Connector in StackBuilder.  
title: StackSync AI Connector  
read_time: '4 min read' 
clusters: ai-validator 
customFields:
ai_index: true  
audience:   
- developer  
- DevOps  
product_version: '1.0'
---
```
## Question 2. 
ai_index is used make the document appear (if set to true) during searches based on the keywords used.  
Cluster field is used to group or club documents that share a common group.  
read_time displays the approximate time that is required for a user to read the document.  

***
# Task 4
Hi @Vasudha, @Aaron, @PM  
Greetings! 
As you are aware that Paul is on leave today, I'll be addressing the issues for you. Since, the errors in the release notes can have huge impact on our customers, I'll be addressing the metadata issue first. Once it's done, I will work on the broken links and get it fixed at the earliest. @Aaron, since the new guide is a part of our upcoming release, I'll get the draft done and share it with you by EOD. Let me know your thoughts on this! Thank you! 

***
# Task 5
Hi @reviewer,  
Greetings! 
Thank you for your valuable feedback! I will definitely get the changes incorporated as per the Style Guide by EOD. Also, it would be great if you could provide me with some examples to refer. Thank you once again!

***


