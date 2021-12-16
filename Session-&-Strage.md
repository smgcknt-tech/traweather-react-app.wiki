# Session
* Session is stored in server-side.
* Session info is going to be removed when user close browser and expires basically in 30 minutes.


# Cookie
Cookie is going to stored in cookie file which is browser's memory space
* components
  * origin server's name
  * Expiration
  * Randomly generated unique number
* Persistent Cookies
  * the cookie gets reset as user leave the web site
* Session Cookie
  * The cookie has been stored in browser until expiration

## Use-case
* login
   * After login, user's info should be stored in server-side. Instead, server response cookie such as session ID to client. the cookie will be stored in browser's file. Every time the user accesses, the server will match the cookie with session info to identify the user.

## Note 
* session info is going to be stored in a file on the server. If I use load-balancer in architecture of my app. I　have to keep that in mind.
* Due to the enforcement of the General Data Protection Regulation in Europe, site owner has to notify user about cookie in advance

# Cache
A cache is a special storage space for temporary files that makes a device, browser, or app run faster and more efficiently. 

# Token

* Stateless. scalable because I don't need to manage authentication status. 

* use-case 
  * After user login, application server　generates encrypted token send it to browser. the browser usually store it in local storage. When user requests something, token is basically included in Http Header's authorization.


# Authentication VS Authorization

| term |meaning|
|---|---|
|Authentication | The process of verifying who someone is |
|Authorization | The process of verifying what specific applications, files, and data a user has access to |
