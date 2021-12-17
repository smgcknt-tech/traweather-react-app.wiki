## What is JWT ?
JSON Web Token (JWT) is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. This information can be verified and trusted because it is digitally signed. JWTs can be signed using a secret (with the HMAC algorithm) or a public/private key pair using RSA or ECDSA.

## Benefits
* Authorization
  *  each subsequent request will include the JWT, allowing the user to access routes, services, and resources that are permitted with that token.
  * Single Sign On is a feature that widely uses JWT nowadays, because of its small overhead and its ability to be easily used across different domains preventing CORS. This feature has High-scalability

## What JWT looks like 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjIwMTM0MDcyIiwibmFtZSI6IlRyYW5nIn0.rI6lvV8D5a2H9E5SJNSK5E0HjtnbApU8ysEOHlhvgQU
### components
  * Header
  * Payload
  * Signature

#### Keep it in your mind
  * Do not put a lot of info or Confidential information　such as password in payload.