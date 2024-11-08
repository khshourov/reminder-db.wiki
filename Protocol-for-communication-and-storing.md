It looks like I’ll go with Apache Avro.
My primary resource for selecting a binary protocol is [Desinging Data-Intensive Applications](https://www.goodreads.com/book/show/23463279-designing-data-intensive-applications). The author also discusses Thrift and Protocol Buffers. While Avro is only slightly more compact than these, it has an advantage in not requiring tag numbers to identify fields. Instead, it uses a reader schema for reading and a writer schema for writing. In Avro, forward compatibility allows an old reader with a new writer, while backward compatibility allows a new writer with an old reader.

Since our data requires a schema, we’ll store each snapshot along with its schema. This allows us to read the schema first and then use it to interpret the data. Because we’re storing schemas with the data, different data types will need separate files. Currently, I anticipate the following data types:
1. Client information
2. Reminder requests
3. Application statistics

These types will become clearer as we design the data models.

For the communication schema, one challenge is accommodating future command types that may change the schema. At the moment, I only foresee reminder requests, query requests and requests for application statistics, but clients also need to negotiate communication protocols with the application. Before sending requests, clients need to specify their consumer channels, which could vary (HTTP, HTTPS, GraphQL, WebSocket, etc.). The negotiation schema should be flexible, allowing consumer channels to provide schema details for dynamic portions while maintaining a consistent general structure. When saving client information, we can store the schema alongside it, as there will only be a limited number of clients.

This approach may also work for reminders and other command-based requests. Each command request could have a fixed portion that indicates how to interpret the rest of the request, but I’ll need to validate that this approach works as expected.

A few key points to consider:

1. Schema backward and forward compatibility
2. Archiving capabilities
3. Idempotence
4. Message passing between components?