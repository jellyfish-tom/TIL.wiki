[SOURCES]
- https://en.wikipedia.org/wiki/Webhook


A webhook in [web development](https://en.wikipedia.org/wiki/Web_development) is a method of augmenting or altering the behavior of a [web page](https://en.wikipedia.org/wiki/Web_page) or [web application](https://en.wikipedia.org/wiki/Web_application) with custom [callbacks](https://en.wikipedia.org/wiki/Callback_(computer_programming)). These callbacks may be maintained, modified, and managed by third-party users and developers who may not necessarily be affiliated with the originating website or application. The term "webhook" was coined by [Jeff Lindsay](https://en.wikipedia.org/w/index.php?title=Jeff_Lindsay_(computer_programmer)&action=edit&redlink=1) in 2007 from the computer programming term [hook](https://en.wikipedia.org/wiki/Hooking).

The format is usually [JSON](https://en.wikipedia.org/wiki/JSON). The request is done as a [HTTP POST](https://en.wikipedia.org/wiki/POST_(HTTP)) request.

Function
Webhooks are "user-defined HTTP callbacks".They are usually triggered by some event, such as pushing code to a repository, a comment being posted to a blog and many more use cases. When that event occurs, the source site makes an HTTP request to the URL configured for the webhook. Users can configure them to cause events on one site to invoke behavior on another.

Common uses are to trigger builds with [continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) systems or to notify [bug tracking systems](https://en.wikipedia.org/wiki/Bug_tracking_system). Because webhooks use HTTP, they can be integrated into web services without adding new infrastructure.

Authenticating the webhook notification
When the client (the originating website or application) makes a webhook call to the third-party user's server, the incoming POST request should be authenticated to avoid a spoofing attack and its timestamp verified to avoid a replay attack. Different techniques to authenticate the client are used:

HTTP [basic authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) can be used to authenticate the client.
The webhook can include information about what type of event it is, and a [shared secret](https://en.wikipedia.org/wiki/Shared_secret) or [digital signature](https://en.wikipedia.org/wiki/Digital_signature) to verify the webhook.
An [HMAC](https://en.wikipedia.org/wiki/HMAC) signature can be included as a HTTP header. GitHub, Stripe and Facebook use this technique.
[Mutual TLS authentication](https://en.wikipedia.org/wiki/Mutual_authentication) can be used when the connection is established. The endpoint (the server) can then verify the client's certificate.
The sender may choose to keep a constant list of [IP addresses](https://en.wikipedia.org/wiki/IP_address) from which requests will be sent. This is not a sufficient security measure on its own, but it is useful for when the receiving endpoint is behind a [firewall](https://en.wikipedia.org/wiki/Firewall_(computing)) or [NAT](https://en.wikipedia.org/wiki/Network_address_translation).