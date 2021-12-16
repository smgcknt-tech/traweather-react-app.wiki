||session|cookie|
|-|-|-|
|strage|server side|client side|
|components|origin server's name, Expiration, Randomly generated unique number||
|expiration|| defined in the cookie|

# Cookie
Cookie is going to stored in cookie file which is browser's memory space
* Persistent Cookies
  * the cookie gets reset as user leave the web site
* Session Cookie
  * The cookie has been stored in browser until expiration

## Use-case
* login
   * After login, user's info should be stored in server-side. Instead, server response cookie to client. the cookie will be stored in browser. Every time the user accesses, the server will match the cookie with session info to identify the user.

## Note 
* session info is going to be stored in a file on the server. If I use load-balancer in architecture of my app. I　have to keep that in mind.
* Due to the enforcement of the General Data Protection Regulation in Europe, site owner has to notify user about cookie in advance