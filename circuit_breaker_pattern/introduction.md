## Circuit Breaker Pattern in Microservices
The Circuit Breaker pattern is like a safety switch for microservices. Suppose your online store depends on a payment service. If that service starts failing repeatedly, the circuit breaker "trips" and stops further calls for a while, perventing cascades and giving the service time to recover.

#### Example:
- Your store makes a request to the payment service to process a payment. Everything works fine.
- Suddenly, the payment service has issues and fails three times in a row.
- The circuit breaker trips and enters an "open" state. Now, when your store tries to contact the payment service, it immediately gets an error response instead of trying to connect again.
- After a set time, the circuit breaker changes to a "half-open" state. It allows a few test requests to see if the payment service is back online.
- If those requests succeed, the circuit breaker resets to "closed", and everything goes back to normal. If they fail, it stays open longer, giving the payment service more time to recover.

### Characteristics of Circuit Breaker Pattern
- Improve fault tolerance by isolating failing dependencies.
- Monitors latency, error rate, and timeouts over a rolling window.
- Prevents cascades by temporarily stopping calls to an unhealthy service.
- Auto-recovers by probing and resetting when the service stabilizes.

### Working and Different States in Circuit Breaker Pattern
The Circuit Breaker pattern typically operates in three main states: Closed, Open, and Half-Open. Each state represents a different phase in the management of interactions between services. Here's an explanation of each state:

#### Close State:
- In the Closed state, the circuit breaker operates normally, allowing requests to flow through between services.
- During this phase, the circuit breaker monitors the health of the downstream service by collecting and analyzing metrics such as response times, error rates, or timeouts.

#### Open State
- When the monitored metrics breach predetermined thresholds, signaling potential issues with the downstream service, the circuit breaker transitions to the Open state.
- In the Open state, the circuit breaker immediately stops forwarding requests to the failing service, effectively isolating it.
- This helps prevent cascading failures and maintains system stability by ensuring that clients receive timely feedback, even when services encounter issues.

#### Half-Open State
- After a specified timeout period in the Open state, transitions to Half-Open state.
- Allows a limited number of trial requests to pass through to the downstream service.
- Monitors responses to determine service recovery.
- If trial requests succeed, indicating service recovery, transitions back to Closed state.
- If trial requests fail, service issues persist.
- May transition back to Open state or remain in Half-Open state for further evaluation.

#### Closed State to Open State:
- Transition Trigger: Request failed with threshold limit.
- When the monitored metrics breach the predefined thresholds while the Circuit Breaker is in the Closed state, indicating potential issues with the downstream service, it transitions to the Open State. This means that the Circuit Breaker stops forwarding requests to the failing service(that is experiencing issues or failures) and provides fallback responses to callers.

#### Half-Open State to Closed State:
- Transition Trigger: Request successful with threshold value.
- After a specified timeout period in the Open state, a limited number of trial requests are allowedn to pass through to the downstream service. If these trial requests are successful and the service appears to have recovered, the Circuit Breaker transitions back to the Closed state, allowing normal traffic to resume.

#### Half-Open State to Open State
- Transition Trigger: Request failed.
- While in the Half-Open state, if the trial requests to the downstream service fail, indicating that the service is still experiencing issues, the Circuit Breaker transitions back to the Open state. This means that requests will again be blocked, and fallback responses will be provided until the service's health improves.