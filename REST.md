[SOURCES]
- https://www.smashingmagazine.com/2016/09/understanding-rest-and-rpc-for-http-apis/
- https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm

REST stands for “representational state transfer,” described by Roy Fielding in his [dissertation](https://www.ics.uci.edu/~fielding/pubs/dissertation/top.htm). 

REST is all about a client-server relationship, where server-side data are made available through representations of data in simple formats, often JSON and XML. These representations for resources, or collections of resources, which are then potentially modifiable, with actions and relationships being made discoverable via a method known as hypermedia. Hypermedia is fundamental to REST, and is essentially just the concept of providing links to other resources.

Beyond hypermedia there are a few other constraints, such as:

- REST must be stateless: **not persisting sessions between requests.**
- Responses should declare cacheablility: helps your API scale if clients respect the rules.
- REST focuses on uniformity: if you’re using HTTP you should utilize HTTP features whenever possible, instead of inventing conventions.

REST is *not only* CRUD, but things are done through mainly CRUD-based operations. REST will use HTTP methods such as `GET, POST, PUT, DELETE, OPTIONS, PATCH` to provide semantic meaning for the intention of the action being taken.

