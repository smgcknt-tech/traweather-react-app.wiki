# What this app is
Traweather is trade-supporting tool specialized for short-term trade. this app is equipped with functions to forecast market, create trade-plan, result-analysis and leave trade diary. 

# Why I created this app
I created this app with love and wish that I want to free other investors from tough workloads eg. stock screening, plan making, result analysis and storing archival data. When you prepare for stock investment, research and planning is important but painfully time-consuming. That's a problem I wanted to solve by this app. Before I get started with this project, I researched existing similar app and it turned out that there are tons of good applications for investment analysis but few application for short-term traders. I anticipated I could differentiate my portfolio from other similar applications by creating app specialized for traders. Moreover, I don't have to get and modify large amount of historical stock data for short-term investment as opposed of app for longterm investment. For the reasons above, I decided to create web-application specialized for trade-analysis.

# Team size
I developed alone. Occasionally, I shared my project with my engineer friends and asked them for UI and security concern to improve my app.

# Some of hardships I faced
* FRONTEND
  * Authorization and authentification by Json-web-token
  * UI design from scratch 
  * React's state management
  * Over-rendering of React components
  * Creating reusable components
  * Unit test (I did't test. Instead, I used user-test)
* BACKEND
  * API usage fee to procure stock data (I am paying for it monthly)
  * Error-handling 
  * Bulk-insert and DB transaction control by node-postgres
  * Streaming of csv data
  * Batch processing to update stock data everyday
  * Monthly server fee for running task on FARGATE.
  * Eliminating aws access-key from file such as .env
  * Configuration of nginx.conf
  * Configuring ECS task definition and container definition.
  * Fixing public ip adress of FARGATE by NLB
  * Volume trick to avoid empty package.json when building container
  * Defining workflow to build CI/CD pipeline by CIRCLE-CI
  * DB migration between development and production

## How I handled issues when I confronted it through my project
* Search reference available on the Internet
  * Official documents (wide and accurate but complex)
  * Check Q&A site eg. stack overflow (not accurate but gives me ad hoc solution)
* Use problem-solving skill
  1. First, grasp the current situation　(as is), secondly, anticipate what it should be (to be). Then, measure the gap between them (what).
  1. Guess the factor that caused the difference (why) and enforce approaches to fix it (how)
  1. Evaluate those approaches based on measurable indicators which is typically called KPI and KGI　(result)
    
* Seek advice from expert or potential user
  * Last resort.(At least, I need to grasp WHAT or WHY by myself before I ask )
  * When I want to get objective opinion I have to resort to this mean eg. user-test.

### eg. How I improved security of my application by using problem-solving
|STEP|DETAIL|
|------|-------|
|AS IS|Until one day, I had managed the access key of aws_IAM_user to upload user's image on S3 bucket with env file and displayed image through object url.|
|TO BE|But, I learned that the access key shouldn't be stored in code and public access to the S3 bucket should be blocked |
|WHAT|I realized that if it is left unfixed, they could lead to the leakage of personal information and unauthorized use of the aws resources. Then I decided to make this concern issue in Github.|
|WHY |The reason why it is risky is related with human errors and malicious attack. You may push access key into code base eg. Github by mistake. Besides, user's private image may be browsed or used from public access of malicious actor. However, I did not want to trade my app's functionality for security.|
|HOW | Through my research (I checked aws-sdk documentation and stackoverflow), I thought these were worthy of a solution <br> * Use pre-siged URL instead of object URL <br> * Use task role which allows my container to access and upload image privately without access key hardcoded in code.|
|RESULT|While enabling upload function, I could delete access key from code and blocked public access to my project's bucket. I confirmed it in staging environment and pushed patched code into production environment |

### eg. Approach based on coding principle
|Acronym|What I did|
|------|-------|
|YAGNI| This represents that you should built it when it is need. For example, I introduced AWS cloud-front into my architecture, but I removed it later because my app doesn't need to deliver heavy static or video content to end user all over the nation or the world through Edge location. For similar reason, I didn't use some libraries like Redux because it is too much for me to utilize in the current stage of development. Instead, I used React hooks such as UseReducer + UseContext and made simple state management structure|
|KISS| This stands for that you should make each program do one thing well. For example, I utilized MVC model to prevent each function from having complicating and long code by separating role into 3 sections.|
|DRY|This means that you should remove repetitive and redundant code. For instance, I created file eg. helper or customHook and stored reusable function there to call it later|


# What I should have done
* I could not keep consistency in the naming of file, API and variable.　Since I thought there was a convention in react to use upper or lower camelcase, I tried to use them in React's component files and I used snake case in backend because I prefer it to camel. But, I ended up using a camel case and a snake case together and ended up with messy code. I should have created naming principle in advance.
* I could not write unit test. Even tough I built a CICD pipeline, I neglected to write the test code.
* I created the database schema　as I develop and the table normalization was inadequate. If the number of tables increased, I would face sever problem.
* REST api. I could not utilize all http method such as put and delete ended up inventing too specific api such as create_user, delete_use, update_user, etc...
* My error-handling was by no means good because I used try-catch and then-catch inconsistently.
* In my architecture, Two load balancers are placed in front of public subnet. NLB and NGINX-proxy. I used NLB to attach elastic IP address to it. I needed the fixed IP address to register it in Route53.

# Efforts made consciously
* Development assuming team development
  * Tried to use git hub flow as a management policy when I use git.
  * Occasionally used pull-request and issues
* Tried not to use ORM, but use SQL statement only for practice of SQL statement.　（I know it is not efficient）

# Reason for choosing each stack
  * React
    * React is so famous library that it came into my mind when I try to create SPA (Single Page Application)
    * React is flexible which is called un-opinionated compared to other JS framework which was appealing to me as a beginner.
  * Node.js
    * I like Node.js
    * Node.js is widely used for realtime application such as live streaming and IoT device.
    * By unifying the development languages of frontend and backend, the burden of development could be reduced.
  * PostgreSQL  
    * Postgres has excellence in functionality compared to other DB, it is expected to continue to be used.
  * NGINX
    * To be honest, I was wondering whether to use apache or nginx, but I wanted to separate the client server and api server, so I decided to adopt nginx that can be used as a reverse-proxy.
  * AWS, Docker, circle ci
    * These stacks are necessary components of modern architecture. I knew that some of them are over-engineered tool for personal project. However, I just wanted to use them for my interest. As a result, I was able to experience a part of work as devOps.
  * Linux (ubuntu)
    * linux tends to be underlying technology for today's software application. Especially, ubuntu is famous among distributions.

# Technology I want to use for next project
* Frontend
  * Vue.js
* Backend
  * AWS DynamoDB
  * AWS cloud formation or terraform
  * AWS CodeCommit, CodeBuild, CodeDeploy
* Methodology
  * REST api
  * OOP




