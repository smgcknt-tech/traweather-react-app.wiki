# What IAM refers to
* Permission system that regulates access to AWS resources.  

# Concepts
|Term|Meaning|
|------|-------|
|Users |Specific Indivisuals, can recieve personal logins |
|Groups|Collection of users |
|Roles |Collection of policies (READ,WRITE...etc) |
|Policies |Low level permission to resources (Allow or Deny) |

### What policy looks like in Json format  
>{ 
 
>>"Version":"2012-10-7"  
>>"Statement":[  
>>>"Effect":"Allow",  
>>>"Action":[   
>>>>"permission"  
>>>>"permission"  
>>]  
>>>>"Resource": "arn:aws:xxxxxxxxxxxxxxxxxx"
>>]  

>}  


