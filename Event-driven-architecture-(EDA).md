[SOURCES]

- https://aws.amazon.com/event-driven-architecture/

## Description

An event-driven architecture (EDA) uses events to trigger and communicate between decoupled services and is common in modern applications built with microservices. An event is a change in state, or an update, like an item being placed in a shopping cart on an e-commerce website. Events can either carry the state (the item purchased, its price, and a delivery address) or events can be identifiers (a notification that an order was shipped).

### Event-driven architectures have three key components: 

1. event producers, 
2. event routers, 
3. and event consumers. 

A producer publishes an event to the router, which filters and pushes the events to consumers. 
Producer services and consumer services are decoupled, which allows them to be scaled, updated, and deployed independently.

The key features of event-based architecture include 

1. asynchronous communication, 
2. event-driven workflows, 
3. eventual consistency.

## Benefits of an event-driven architecture

### 1. Scale and fail independently

By decoupling your services, they are only aware of the event router, not each other. This means that your services are interoperable, but if one service has a failure, the rest will keep running. The event router acts as an elastic buffer that will accommodate surges in workloads.

### 2. Develop with agility

You no longer need to write custom code to poll, filter, and route events; the event router will automatically filter and push events to consumers. The router also removes the need for heavy coordination between producer and consumer services, speeding up your development process.

### 3. Audit with ease

An event router acts as a centralized location to audit your application and define policies. These policies can restrict who can publish and subscribe to a router and control which users and resources have permission to access your data. You can also encrypt your events both in transit and at rest.

### 4. Cut costs

Event-driven architectures are push-based, so everything happens on-demand as the event presents itself in the router. This way, you’re not paying for continuous polling to check for an event. This means less network bandwidth consumption, less CPU utilization, less idle fleet capacity, and less SSL/TLS handshakes.

## Example of EDA (Event Driven Architecture) for e-commerce site

<img width="1169" alt="image" src="https://github.com/jellyfish-tom/TIL/assets/433674/df0cee01-706c-4437-9f89-57bc714860df">

## When to use this architecture

### 1. Cross-account, cross-region data replication

You can use an event-driven architecture to coordinate systems between teams operating in and deploying across different regions and accounts. By using an event router to transfer data between systems, you can develop, scale, and deploy services independently from other teams.

### 2. Resource state monitoring and alerting

Rather than continuously checking on your resources, you can use an event-driven architecture to monitor and receive alerts on any anomalies, changes, and updates. These resources can include storage buckets, database tables, serverless functions, compute nodes, and more.

### 3. Fanout and parallel processing

If you have a lot of systems that need to operate in response to an event, you can use an event-driven architecture to fanout the event without having to write custom code to push to each consumer. The router will push the event to the systems, each of which can process the event in parallel with a different purpose.

### 4. Integration of heterogeneous systems

If you have systems running on different stacks, you can use an event-driven architecture to share information between them without coupling. The event router establishes indirection and interoperability among the systems, so they can exchange messages and data while remaining agnostic.

## Should you use an event-driven architecture?

Event-driven architectures are ideal for improving agility and moving quickly. They’re commonly found in modern applications that use microservices, or any application that has decoupled components. When adopting an event-driven architecture, you may need to rethink the way you view your application design. To set yourself up for success, consider the following:

• The durability of your event source. Your event source should be reliable and guarantee delivery if you need to process every single event. 

• Your performance control requirements. Your application should be able to handle the asynchronous nature of event routers. 

• Your event flow tracking. The indirection introduced by an event-driven architecture allows for dynamic tracking via monitoring services, but not static tracking via code analysis. 

• The data in your event source. If you need to rebuild state, your event source should be deduplicated and ordered.



## Pros: 

- Are easily adaptable to complex, often chaotic environments
- Scale easily
- Are easily extendable when new event types appear

## Cons:

- [Testing can be complex](https://content.microfocus.com/ai-test-automation-tb/ai-test-automation-examples&utm_source=techbeacon&utm_medium=referral&utm_campaign=7014J000000dVOkQAM) if the modules can affect each other. While individual modules can be tested independently, the interactions between them can only be tested in a fully functioning system.

- Error handling can be difficult to structure, especially when several modules must handle the same events.
- When modules fail, the central unit must have a backup plan.
- Messaging overhead can slow down processing speed, especially when the central unit must buffer messages that arrive in bursts.
- Developing a systemwide data structure for events can be complex when the events have very different needs.
- Maintaining a transaction-based mechanism for consistency is difficult because the modules are so decoupled and independent.

## Best for:

- Asynchronous systems with asynchronous data flow
- Applications where the individual data blocks interact with only a few of the many modules
- User interfaces