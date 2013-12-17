The library contains two distinct objects for RESTful web requests, `[rest]` and `[oauth]`. Both objects have a lot of functionality in common, but are used in differenct scenarios: `[rest]` is used for simple RESTful requests, and can issue `GET`, `POST`, `PUT` and `DELETE`. `[oauth]` is used for [OAuth 1.0](http://tools.ietf.org/html/rfc5849) requests. Due to the architecture of OAuth 1.0, only `GET` and `POST` requests are supported.

## Common Functionality

### Setting HTTP Timeout And Cancelling Requests
Using the `[timeout(` message, you can set and clear the timeout to wait for a response from the object. Issuing the message with a numerical value will set the timeout to the value in milliseconds, the message without any parameter will clear the value, and the object will wait for a response infinitely.

You can cancel an ongoing request using the `[cancel(` message. If the request has already reached the web server, then an action on the server may already be in progress, only waiting for a response is then cleared.

As the objects are operating in a seperate thread, cancelling a request may need some time to cleanup the object, so you may need to wait for a small timespan to be available again. If you want to cancel a request and issue a new one right after it, the object may still be locked. Use a small delay to start the new request, 10 milliseconds is a good start for twiddling with the value.

### Disabling Checking TLS Certificates
If the server uses a self-signed TLS certificate or the certificate authority (CA) is not recognised by your setup, an SSL secured request will fail with an error message of `SSL peer certificate or SSH remote key was not OK`. To disable checking for valid certificates, use a message of `[sslcheck 0(`. You can reenable the check with `[sslcheck 1(`

**Caveat:**
Before doing that, [you should be aware of the risks](http://pic.dhe.ibm.com/infocenter/wmqv7/v7r1/topic/com.ibm.mq.doc/sy10670_.htm).

## `[rest]`: HTTP Requests
(TODO)

## `[oauth]`: OAuth 1.0 Requests
(TODO)
