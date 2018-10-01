[SOURCES]
- https://en.wikipedia.org/wiki/SOAP

### Simple Object Access Protocol

- messaging protocol specification for exchanging structured information in computer network
- it uses ***XML*** Information Set for its message format, and relies on application layer protocols, most often Hypertext Transfer Protocol (HTTP) or Simple Mail Transfer Protocol (SMTP), for message negotiation and transmission.
- it consists of three parts:
    - an envelope, which defines the message structure and how to process it
    - a set of encoding rules for expressing instances of application-defined datatypes
    - a convention for representing procedure calls and responses

SOAP has three major characteristics:
- extensibility
- neutrality (SOAP can operate over any protocol such as HTTP, SMTP, TCP, UDP, or JMS)
- independence (SOAP allows for any programming model)