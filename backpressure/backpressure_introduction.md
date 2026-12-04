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
- TCP Flow Control
- TCP Congestion Control
- Leaky Bucket
- Token Bucket
- Reactive Streams