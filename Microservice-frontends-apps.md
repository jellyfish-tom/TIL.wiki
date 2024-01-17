[SOURCES]
- https://getwebstack.com/blog/micro-apps-vs-microservice-vs-micro-frontends/index.html
- https://micro-frontends.org/
- https://martinfowler.com/articles/micro-frontends.html
- https://www.trendmicro.com/en_nz/devops/21/h/micro-frontend-guide-technical-integrations.html
- https://blog.stackademic.com/the-problem-with-micro-frontends-32c6b9597ba7

### What is microservice

It is an application which is loosely coupled, highly testable, independently deployed, defining clear business domain boundary and maintain by a relatively small team

### What are Micro Frontends?
The term Micro Frontends first came up in [ThoughtWorks Technology Radar](https://www.thoughtworks.com/radar/techniques/micro-frontends) at the end of 2016. It extends the concepts of micro services to the frontend world. The current trend is to build a feature-rich and powerful browser application, aka single page app, which sits on top of a micro service architecture. Over time the frontend layer, often developed by a separate team, grows and gets more difficult to maintain. That’s what we call a [Frontend Monolith](https://www.youtube.com/watch?v=pU1gXA0rfwc).

The idea behind Micro Frontends is to think about a website or web app as a composition of features which are owned by independent teams. Each team has a distinct area of business or mission it cares about and specialises in. A team is cross functional and develops its features end-to-end, from database to user interface.

However, this idea is not new. It has a lot in common with the [Self-contained Systems](http://scs-architecture.org/) concept. In the past approaches like this went by the name of [Frontend Integration for Verticalised Systems](https://www.otto.de/jobs/en/technology/techblog/blogpost/architecture-principles-2013-04-15.php). But Micro Frontends is clearly a more friendly and less bulky term.

### Core Ideas behind Micro Frontends

**Be Technology Agnostic**

Each team should be able to choose and upgrade their stack without having to coordinate with other teams. [Custom Elements](https://micro-frontends.org/#the-dom-is-the-api) are a great way to hide implementation details while providing a neutral interface to others.

**Isolate Team Code**

Don’t share a runtime, even if all teams use the same framework. Build independent apps that are self contained. Don’t rely on shared state or global variables.

**Establish Team Prefixes**

Agree on naming conventions where isolation is not possible yet. Namespace CSS, Events, Local Storage and Cookies to avoid collisions and clarify ownership.

**Favor Native Browser Features over Custom APIs**

Use [Browser Events for communication](https://micro-frontends.org/#parent-child-communication--dom-modification) instead of building a global PubSub system. If you really have to build a cross-team API, try keeping it as simple as possible.

**Build a Resilient Site**

Your feature should be useful, even if JavaScript failed or hasn’t executed yet. Use [Universal Rendering](https://micro-frontends.org/#server-side-rendering--universal-rendering) and Progressive Enhancement to improve perceived performance.

## Comparison

<img width="699" alt="image" src="https://github.com/jellyfish-tom/TIL/assets/433674/dab62e19-7e49-448b-a297-01afac44890a">


### Problems with Microfrontends

https://blog.stackademic.com/the-problem-with-micro-frontends-32c6b9597ba7

### Communicating betweeen microfrontends

https://dev.to/luistak/cross-micro-frontends-communication-30m3

- Best Solution (17.01.2024)
> - https://github.com/luistak/windowed-observable?tab=readme-ov-file
> - https://github.com/luistak/windowed-observable/blob/master/packages/react/README.md