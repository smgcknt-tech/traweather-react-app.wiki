# BASICS
## CLIENT-SERVER SYSTEM
CSS is a distributed application framework dividing tasks between servers and clients
|name|role|eg|
|---|----|----|
|client|service requester|desktop browser|
|server|provider of resource or service|database server, web application server, |
### Benefits
* Load-balancing. Client offloads server's tasks
* Easy to specify source of problem.
* Redundant architecture made up of a couple of servers. 

## 3 tier application 
### What is 3 tier application

Three-tier architecture is a well-established software application architecture That organizes applications into three logical and physical computing tiers: The presentation tier, or user interface; the application tier, where data is processed; and the data tier, where the data associated with the application is. This methodology is often used to determine server structure.
|name|role|eg|
|---|----|----|
|presentation tier| The screens with which users interact. It is responsible for the structure, styling, and interactivity of apps.|HTML or CSS hosted on web server such as appatch|
|application tier|The place that stores business logic that can add, delete or modify data in the data tier by dynamically processing data collected from presentation tier.| Program run by server-side language such as node.js. Eg login or transaction. The program is basically relevant to SQL or ORM|
|data tier|The place where the information processed by the application is stored and managed|Data stored in DB such as MySql or PostgreSQL|

### Difference between MVC
* MVC is Methodology to manage component or file structure of source code  hosted on application or web server. Whereas 3 tier model refers to data flow from client to server

### Recent trends
border between Presentation tier and application tier is getting ambiguous because of web frameworks such as react.js having virtual DOM. These frameworks can handle complex logic on browser.