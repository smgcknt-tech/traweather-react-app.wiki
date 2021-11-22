# What IAM refers to
* Permission system that regulates access to AWS resources.  

![](https://docs.aws.amazon.com/ja_jp/IAM/latest/UserGuide/images/intro-diagram%20_policies_800.png)


# Concepts
|Term|Meaning|
|------|-------|
|Users |Specific Indivisuals, can recieve personal logins |
|Groups|Collection of users |
|Roles |Collection of policies (READ,WRITE...etc). No access-key granted.|
|Policies |Low level permission to resources (Allow or Deny) |

|IAM ROLE|     |
|------|-------|
|TRUST|Who can assume this role|
|Permissions|What you can do after assuming a role|


# Referance
https://devlog.arksystems.co.jp/2020/03/12/9338/

|Policy|     |
|------|-------|
|Identity-base|AWS management policy|
||Customer management policy|
|Inline Policy|(not recommended)|

## Evaluation Logic
![](https://docs.aws.amazon.com/IAM/latest/UserGuide/images/PolicyEvaluationHorizontal111621.png)


|-|Resource|Identity|
|-|-|-|
|IAMUSER|*|*|
|IAMGROUP|*|*|
|IAMROLE|*|*|
|IAMPOLICY|*||

|-|ENTITY|PRINCIPLE|
|-|-|-|
|IAMUSER|*|*|
|FEDERATED USER|*|*|
|IAMROLE|*|*|
|IAMPOLICY||*|
* USERGROUP is not included in principal
* Federated User refers to Google , FaceBook and so on.


### What policy looks like in Json format  
>{ 
 
>>"Version":"2012-10-7"  
>>"Statement":[  
>>>"Effect":"Allow",  
>>>"Action":[   
>>>>"permission"  
>>>>"permission"  

>>>]   
>>>"Resource": "arn:aws:xxxxxxxxxxxxxxxxxx"

>>]  

>} 

* Policy Element
  * Version
  * Id
  * Statement
  * Sid
  * Effect
  * Principle
  * NotPrincipal
  * Action
  * NotAction
  * Resource
  * NotResource





# Example of Attaching IAM ROLE
![Screen Shot 2021-11-19 at 16 58 25](https://user-images.githubusercontent.com/54715182/142586601-f649e6bc-06c6-472f-abfb-0da6b6c33d9b.png)

# Best Practice
* Don't use root user.
* Use Least Privilege Model.
  * give users minimum permissions to perform their tasks.
* Use IAM role instead of IAM user to prevent access key from being leaked.


# Referance

https://devlog.arksystems.co.jp/2020/03/12/9338/#

