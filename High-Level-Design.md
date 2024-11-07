Here’s a high-level diagram, which will serve as our initial design. As I learn more, I’ll continue refining and improving it.

![High Level Design](https://github.com/khshourov/draw.io/blob/main/reminderdb.hld.png)

Here’s how the various components shown in the diagram will interact:

1. Client Connection: A client will use a connector in their preferred language to connect to the application. Communication will be facilitated through a standard binary protocol (e.g., Protocol Buffers or Avro), on top of which I’ll build a custom protocol.

2. Client Commands: The Command Multiplexer will receive client requests, which can include:

    • Auth Request: Authenticates the client.\
    • Remind Request: Schedules reminders for a specified interval. Remind requests can be created, updated, or deleted.\
    • Info Request: Provides the client with different types of information (authorization may be needed to restrict certain data types).\

3. Command Multiplexer: The multiplexer routes each command to the appropriate component for processing. Currently, we have a single component, Engine, to handle Remind Requests.

4. Engine:

    • Processing: The Engine stores each request and, once the timeout expires, sends a notification to the client. Upon initial connection, the client will negotiate the protocol for receiving notifications.\
    • Snapshot Procedure: The Engine periodically saves all requests to disk. Key considerations include:

    1. Separate Snapshot Process: A separate process should handle disk storage to avoid delaying request/response processing.
    2. Data Recovery: Upon application startup, saved data should be reloaded.
    3. Incremental Loading: To prevent delay or loss of reminders with timeouts close to the startup duration, snapshot data loading should be incremental. For instance, if loading takes 10 seconds, incremental loading would allow processing reminders whose timeouts fall within that window. Similarly, only requests not impacted by snapshot save and load times should be stored. Efficient data storage design will also be needed for incremental retrieval.

5. Sender: The Sender component is relatively straightforward. Upon receiving a notification from the Engine, it uses the pre-negotiated protocol to deliver it to the client. A key design decision is how to manage notification delivery:

    • Single-Thread vs. Multi-Threading: A single-threaded approach could delay notifications if one notification is slow to send, whereas a new thread for each notification could be resource-intensive. A balanced approach may work best, perhaps with single-thread handling for quick notifications and a thread pool for others.

This concludes our current high-level design (HLD). I’ll continue to update it as I gain new insights.

Next steps include choosing a specific binary protocol and designing the request schema.