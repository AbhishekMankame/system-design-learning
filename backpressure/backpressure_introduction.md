## Back Pressure in Distributed Systems
Back pressure is a mechanism that lets a slow component signal fast upstream components to reduce the rate of data they send.
- It prevents overload, buffer overflow and cascading failures by matching the data inflow to the receiver's processing capacity.
- It works through feedback signals, bounded buffers, rate limits or pull-based consumption.

### How back pressure works?
- Flow Control: The data inflow is matched to the processing capacity of the downstream component.
- Feedback Loop: The receiver monitors its own load and signals the sender to slow down or pause when its limit.
- Congestion Avoidance: Bounded buffers with thresholds trigger back pressure signals before they overflow.
- Buffer Management: Bounded buffers with thresholds trigger back pressure signals before they overflow.
- Scaling and Resource Allocation: Horizontal scaling and load balancing add capacity, so back pressure triggers less often. They are not back pressure signals themselves.
- Application-Level Control: Queues are sized so the consumption rate keeps up with the arrival rate, and requests are limited per unit of time.

### Back Pressure Algorithms:
- TCP Flow Control: The receiver advertises a window size, and the sender sends no more data than that window before waiting for acknowledgements.
- TCP Congestion Control: Remp amd Cubic infer congestion from packet loss, while BBR estimates bandwidth and round-trip time, and each adjusts the sending rate.
- Leaky Bucket: Data leaves at a constant rate, and new data is discarded or queued when the bucket is full.
- Token : Tokens are added at a fixed rate, data is sent only when tokens are available, and short bursts are allowed.
- Reactive Streams: The subscriber requests a number of items from the publisher, which never sends more than requested. Project Reactor, Akka Streams and RxJava implement it.

### Examples and Use Cases
- Apache Flink: Operators use credit-baesd flow control, so a slow operator slows the upstream operators feeding it.
- Apache Kafka: kafka uses a pull-based model, so consumers read at their own pace and the broker stores unread messages on disk.
- MongoDB: Flow  control throttles writes on the primary when secondaries lag behind in replication.
- Redis: Client output buffer limits disconnect clients that cannot consume replies fast enough. Redis does not signal clients to slow down.
- Microservices and API Gateways: An overloaded service returns HTTP 429 (Too Many Requests), and gateways apply rate limiting and circuit breakers to protect backend services.
- Message Queues: Amazon SQS is pull-based, so consumers poll at their own rate, and teams use queue depth to scale consumers or limit producers. Google Cloud Pub/Sub supports flow control settings in subscribers to limit outstanding messages.
- Content Delivery Networks: CDNs protect origin servers using requests collapsing, origin shielding and rate limiting.

### Challenges:
- System Stability: It stops any one component from being overwhelmed, reducing the risk of crashes.
- Efficient Resource Use: CPU, memory and bandwidth are not wasted on work that cannnot be processed in time.
- Less Data Loss: Bounded buffers and controlled inflow reduce dropped messages.
- Predictable Behavior: Components work within their capacity, so latency stays more consistent under load.
- Easier Debugging: Where back pressure builds up points to the slow component.

### Benefits:
- System Stability: It stops any one component from begin overwhelmed, reducing the risk of crashes.
- Efficient Resource Use: CPU, memory, and bandwidth are not wasted on work that cannot be processed in time.
- Less Data Loss: Bounded buffers and controlled inflow reduce dropped messages.
- Predictable Behavior: Components work within their capacity, so latency stays more consistent under load.
- Easier Debugging: Where back pressure builds up points to the slow component.