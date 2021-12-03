# What this app is
Traweather is trade-supporting tool specialized for short-term trade. this app is equipped with functions that I wish I could use when I prepare for trading plan. I could not implement all functions I wanted to add to this app. But, I at least made this app with love and wish that I want to free other investor from tough workloads eg. stock screening, plan making and feedback.
# Why I created this app
The reason is simple. I needed this app or I could not develop with affection. When you prepare for stock investment research and planning is important but time-consuming. That's a problem I want to solve by this app. Before kick-off, I investigated existing similar app. As a result, it turned out that there are tons of good application for investment analysis but few application for traders. I guessed I could differentiate my portfolio by creating app specialized for traders. Moreover, I don't have to get and modify large amount of historical stock data for short-term investment unlike longterm. For the reasons above, I decided to create web-application specialized for trade-analysis.

# some of hardships I faced
* FRONTEND
  * UI design (it was hard because I didn't want my app to be clone app of something. But I referred to the design of some sites)
  * State management of React and mitigating over-rendering of component (this project was my first time to use React, )
  * Writing test code (I ended up with no test done)
* BACKEND
  * Determining how to procure stock data (I ended up with paying for API)
  * Monthly server fee (serverless service like fargate helped me with cost-control and freed me from fine tune of server)
  * fixing public ip adress of fargate and making site SSL-enable
  * Deploying nginx reverse-proxy container on ecs (it always went down just after provision)
  * Building a simple micro　service using docker
  * Building CICD pipeline by circle ci 
  * Security problem provoked by AWS IAM and risk of public access to aws s3
  * Deciding the way of migration to fill gap of DB schema between production and development

## How I handled issues when I confronted it through my project
* Search reference available on the Internet
  * Official document (Wide and accurate but complex)
  * Check Q&A site eg. stack overflow (not accurate but gives me instant solution)
* Use problem-solving skill
  1. First, grasp the current situation　(as is), secondly, anticipate what it should be (to be). Then, measure the gap between them (what).
  1. Guess the factor that caused the difference (why) and enforce approaches to fix it (how)
  1. Evaluate those approaches based on measurable indicators which is typically called KPI and KGI　(result)
    
* Seek advice from expert or potential user
  * Last resort.(At least, I need to grasp WHAT or WHY by myself before I ask )
  * When I want to get objective opinion I have to resort to this mean eg. user-test to improve UI.
* tools I often use
  * stack overflow　　
  * github issues opened by other engineers
  * google search with search operators

### eg. How I improved security of my application
|step|detail|
|------|-------|
|AS IS|Until one day, I had managed the access key of aws_IAM_user to upload user's image on S3 bucket with env file and displayed image through object url.|
|TO BE|But,I learned that the access key shouldn't be stored in code and public access to the S3 bucket should be blocked |
|WHAT|I realized that if it is left unfixed, they could lead to the leakage of personal information and unauthorized use of the aws resources. Then I decided to make this concern issue in github.|
|WHY |The reason why it is risky is related with human errors and malicious attack. You may push access key into code base eg. github by mistake.Besides, user's private image may be browsed or used from public access of malicious actor. However, I did not want to trade my app's functionality for security.|
|HOW | Through my research (I checked aws-sdk documentation and stackoverflow), I thought these were worthy of a solution <br> * Use pre-siged URL instead of object URL <br> * Use task role which allows my container to access and upload image privately without access key embeded in code.|
|RESULT|While enabling upload function, I could delete access key from code and blocked public access to my project's bucket. I confirmed it in staging environment and pushed patched code into production environment |

### eg. Approach based on coding principle
|acronym|what I did|
|------|-------|
|YAGNI| This represents that you should built it when it is need. For example, I introduced AWS cloudfront into my architecture, but I removed it later because my app doesn't need to deliver heavy static or video content to end user all over the nation or the world through Edge location. For similar reason, I didn't use some libraries like Redux because it is too much for me to utilize in the current stage of development.Instead, I used UseReducer + UseContext and made simple global store|
|KISS| This stands for that make each program do one thing well. For example, I utilized MVC model to prevent each function from having complicating and long code by separating role into 3 sections. I also wrote module function consciously so that the unit test would be easier to do later. (Although some code ended up with being complex)|
|DRY|This means that you should remove repetitive and redundant code. For instance, I created file eg. helper or customHook and stored reusable function there to call it later|


# What I should have done
* I could not keep consistency in the naming of file, API and variable.　Since I thought there was a convention in react to use them　, I tried 
 to use upper or lower camelcase in React's component files and snake case in backend because I prefer it to camel. But, I ended up using a camel case and a snake case together and ended up with unreadable code.I should have created naming principle in advance.

* I could not write unit test. Even tough I built a CICD pipeline by circle ci, I neglected to write the test code.
* I created the database schema　as I develop and the table normalization was inadequate. If the number of tables increased, I would face sever problem.

# Efforts made consciously
* Development assuming team development
  * Tried to use git hub flow as a management policy when I use git.
  * Occasionally used pull-request and issues
* Tried not to use ORM, but use SQL statement only for practice of SQL statement.　（I know it is not efficient）

# Reason for choosing each stack
* Tried to use common technology used in any development 
  * eg. React
    * React is so famous library that it came into my mind when ii try to create SPA (Single Page Application)
    * React is flexible and unopinionated comapared to other JS framework which was appealing to me as a beginner.
    * Leaning React helps me learn React native in the future by which I can develop smartphone app available on IOS and Android.
  * eg. Node.js
    * Javascript is expected to increase usage rate in the future
    * By unifying the development languages of frontend and backend, the burden of development could be reduced.
  * eg. PostgreSQL  
    * Probably inferior to MySQL in terms of usage rate, but having excellence in functionality, it is expected to continue to be used.
  * eg. nginx
    * To be honest, I was wondering whether to use apache or niginx, but I wanted to separate the client server and api server, so I decided to adopt nginx that can be used as a reverse-proxy.
  * eg. AWS, Docker, circle ci
    * These stack are necessary components of modern architecture. I knew that some of them are over-engineered tool for personal project. But , I just wanted to use them for my interest. As a result, I was able to experience a part of work as devOps.
  * eg. linux (ubuntu)
    * linux tends to be underlying technology for today's software application. Especially, ubuntu is famous among distributions.