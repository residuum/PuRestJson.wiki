The library contains two distinct objects for RESTful web requests, `[rest]` and `[oauth]`. Both objects have a lot of functionality in common, but are used in differenct scenarios: 

`[rest]` is used for simple RESTful requests, and can issue `GET`, `POST`, `PUT` and `DELETE`. 

`[oauth]` is used for [OAuth 1.0](http://tools.ietf.org/html/rfc5849) requests. Due to the architecture of OAuth 1.0, only `GET` and `POST` requests are supported.

## Common Functionality
Both `[rest]` and `[oauth]` can be initialized with a base URL and additional parameters either as creation arguments or using the `[init(` message.

After a successful HTTP request (HTTP stati 200 and smaller than 300), both objects will output the message body on the left outlet, followed by a `bang` on the right outlet. HTTP redirects by stati 301 and 302 are followed by the objects.

If the HTTP result is not successful as defined above, then the right outlet will output a float with the HTTP error code, and on the console the HTTP status will be output as an error message, e.g. `HTTP error while performing request: 404` on console, `404` on right outlet.

If there is an error during the HTTP request (timeout, DNS problems), then the right outlet will output a list with the cURL error code and the message, while additionally outputting the message on the console, e.g. `Error while performing request: Timeout was reached` on console, `28 Timeout was reached` on right outlet.

With this information you can distinguish a HTTP error from a cURL error, and react accordingly.

### Setting HTTP Timeout And Cancelling Requests
Using the `[timeout(` message, you can set and clear the timeout to wait for a response from the object. Issuing the message with a numerical value will set the timeout to the value in milliseconds, the message without any parameter will clear the value, and the object will wait for a response infinitely.

You can cancel an ongoing request using the `[cancel(` message. If the request has already reached the web server, then an action on the server may already be in progress, only waiting for a response is then cleared.

As the objects are operating in a seperate thread, cancelling a request may need some time to cleanup the object, so you may need to wait for a small timespan to be available again. If you want to cancel a request and issue a new one right after it, the object may still be locked. Use a small delay to start the new request, 10 milliseconds is a good start for twiddling with the value.

### Setting HTTP Headers
With the `[header(` message, you can set an additional HTTP header. This message needs at least one additional symbol parameter. More than one additional parameters will be concatenated with a space.

Sending the message again will add new HTTP headers and not clear existing ones. 

To clear the HTTP headers, use `[header_clear(` without any parameter.

**Examples:**

Some webservices return different values for different `Accept:` HTTP headers. In that case, you can use
`[header Accept: application/json(` to add the line `Accept: application/json` to the HTTP request.

Github requires a `User-Agent:` HTTP header to return value. You can use `[header User-Agent: My User Agent(` to set the value.

### Downloading to File
The `[file(` message with an additional parameter will set the path to a file, where the downloaded content will be stored. This will not check immediately, if the file is writable, as this property in the file system may change any time.

If a file path is set, then a successful download will not be output on the left outlet, but will be written to that location. If that location is not writable to Pd, then the content will generate output on the left outlet regardless, and post a message to the console.

The right outlet of `[rest]` and `[oauth]` will output the same values as with a other HTTP request.

To clear the download location, use a `[file(` message without a parameter.

### Disabling Checking TLS Certificates
If the server uses a self-signed TLS certificate or the certificate authority (CA) is not recognised by your setup, an SSL secured request will fail with an error message of `SSL peer certificate or SSH remote key was not OK` and a `51 SSL peer certificate or SSH remote key was not OK` on the right outlet. To disable checking for valid certificates, use a message of `[sslcheck 0(`. You can reenable the check with `[sslcheck 1(`

**Caveat:**
Before doing that, [you should be aware of the risks](http://pic.dhe.ibm.com/infocenter/wmqv7/v7r1/topic/com.ibm.mq.doc/sy10670_.htm).

## `[rest]`: HTTP Requests
(TODO)

## `[oauth]`: OAuth 1.0 Requests
(TODO)
