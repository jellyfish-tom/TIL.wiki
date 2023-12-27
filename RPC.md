[SOURCES]
- https://www.geeksforgeeks.org/difference-between-rest-api-and-rpc-api/
- https://www.geeksforgeeks.org/remote-procedure-call-rpc-in-operating-system/

### RPC APIs

[Remote Procedure Call (RPC)](https://www.geeksforgeeks.org/remote-procedure-call-rpc-in-operating-system/) is a methodology used for constructing distributed, client-server-based applications. It is also called a subroutine call or a function call. It is based on conventional local procedure calling so that the called procedure need not exist in the very same address space as the calling procedure executes. RPC is very well suited for a client-server interaction in which the flow of control lingers between the two. The client and server do not both execute at the same time instead the thread of execution jumps from one to another.

** When making a Remote Procedure Call: **

1. The calling environment is suspended, procedure parameters are transferred across the network to the environment where the procedure is to execute, and the procedure is executed there. 

2. When the procedure finishes and produces its results, its results are transferred back to the calling environment, where execution resumes as if returning from a regular procedure call. 

** NOTE: ** RPC is especially well suited for client-server (e.g. query-response) interaction in which the flow of control alternates between the caller and callee. Conceptually, the client and server do not both execute at the same time. Instead, the thread of execution jumps from the caller to the callee and then back again. 

### Advantages of RPC APIs

They provide usage op applications in both local and distributed environments.
It provides ABSTRACTION.
They have lightweight payloads, therefore, provides high performance.
They are easy to understand and work as the action is part of the URL.

### Disadvantages of RPC APIs

It can be implemented in many ways as it is not well standardized.
It has no flexibility for hardware architecture.
Following is a table of differences between REST and RPC