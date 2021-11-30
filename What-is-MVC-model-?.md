## Goal
* To split a large application into sections that all have their own purpose.
* To make creating　complex application much easier.

## Role of each section
|name|role|
|--------|------|
|Controller |responsible for handling all requests from client, and act as intermediate section. Should not contain very much code and interact with DB directly . It asks the model for info based on the request and focus on response based on what the model returns.|
|Model|Responsible for handling all of the data logic of the request. eg. creating, updating, deleting.|
|View| Hundles data presentation which is typically template file that dynamically renders HTML. View doesn't worry about the final presentation of the data and never interact with model directly  |

## My impression through development
By using MVC model, presentation of data and logic of data are completely separated and it brings the folloing benefits

* High maintainability. It is easy to identify code which is source of error when amount of files and code has increased especially.
* It helps me develop application based on 3-tier Application Architecture without being too conscious of that.



