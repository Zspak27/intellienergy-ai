# IntelliEnergy AI — System architecture

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: https://github.com/Zspak27/intellienergy-ai/blob/main/index.html. Static review only; runtime tests and applicant authorship are not established by this document.

```mermaid
flowchart TD
 S[Synthetic devices] --> M[Simulation state]
 G[External gateway: GET /devices] -.-> P[Physical state]
 M --> A[Aggregation and analytics]
 P --> A
 A --> D[Dashboard and advisory logs]
 A --> C[CSV export]
```
The browser holds separate state objects for simulation and physical mode. The simulation clock advances one minute per tick, with a two-second scheduler. Three initial simulated devices represent HVAC, lighting and motor loads. The physical branch polls an external HTTP gateway using a bearer token; the gateway itself is not present in the reviewed public file listing. No direct MQTT or WebSocket client is implemented in this HTML. Canvas draws demand history and forecast. No persistent database or physical switching is implemented.
