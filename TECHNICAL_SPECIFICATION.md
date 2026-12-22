# IntelliEnergy AI — Technical specification

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: https://github.com/Zspak27/intellienergy-ai/blob/main/index.html. Static review only; runtime tests and applicant authorship are not established by this document.

| Requirement | Source-review status |
|---|---|
| Demand, voltage, current, cost and energy | Present in browser logic |
| Device registry and duplicate ID rejection | Present |
| Anomaly detection and linear forecast | Present |
| Threshold rule and recommendations | Advisory only |
| CSV and mode separation | Present |
| Physical gateway polling | Client present; end-to-end untested |
| MQTT, WebSocket, persistence, RBAC | Not established in reviewed frontend |

Non-functional targets (not measured): responsive layout, accessible controls, reliable data validation, TLS, credential protection and reproducible tests. Physical status currently trusts gateway flags; stale or omitted records may remain online after successful polling. Production use requires freshness checks and schema validation.
