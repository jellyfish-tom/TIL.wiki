[SOURCES]
- https://mobilelive.medium.com/rest-vs-graphql-vs-grpc-comparing-three-modern-api-technologies-9ba58abadd82

gRPC is a high-performance, open-source framework developed by Google. It enables efficient communication between services and supports various programming languages. gRPC uses the Protocol Buffers data format and provides bi-directional streaming capabilities, making it well-suited for scenarios requiring real-time updates and low-latency communication.

### High Performance and Efficiency
gRPC provides high-performance communication thanks to its use of Protocol Buffers and binary data serialization. It offers efficient payload size and serialization/deserialization capabilities, making it faster than REST or GraphQL in certain scenarios.

### Streaming Capabilities
gRPC supports both unary and bi-directional streaming, allowing for efficient real-time communication between services. Streaming can be useful for scenarios where continuous data exchange is required, such as IoT applications or collaborative editing systems.

### Language and Platform Independence
gRPC supports multiple programming languages, making it an attractive option for building polyglot systems. It generates client and server code in various languages, allowing developers to work with their preferred language.

### Error Handling and Status Codes
gRPC has a well-defined error handling mechanism and uses status codes to indicate the result of an RPC (Remote Procedure Call). It provides rich error details, allowing developers to handle errors more effectively.
