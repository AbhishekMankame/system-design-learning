## Back Pressure in Distributed Systems
Back pressure is a mechanism that lets a slow component signal fast upstream components to reduce the rate of data they send.
- It prevents overload, buffer overflow and cascading failures by matching the data inflow to the receiver's processing capacity.
- It works through feedback signals, bounded buffers, rate limits or pull-based consumption.