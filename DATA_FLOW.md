# IntelliEnergy AI — Data flow and analytical methods

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: https://github.com/Zspak27/intellienergy-ai/blob/main/index.html. Static review only; runtime tests and applicant authorship are not established by this document.

```mermaid
flowchart LR
 I[Device watts and timestamp] --> P[Aggregate kW]
 P --> E[Integrate kWh]
 P --> A[Anomaly and forecast]
 P --> R[Threshold rule]
 E --> C[Cost and CSV]
 A --> D[Dashboard]
 R --> D
```
- Demand = sum of online device watts / 1000.
- Energy uses trapezoidal integration of consecutive demand samples over elapsed hours; intervals greater than 0.1 hours are skipped.
- Cost = session kWh × tariff. Projected 30-day savings = max(0, baseline kW − demand kW) × 720 × tariff; assumes constant demand and is not realised savings.
- Anomaly compares current demand with up to 30 prior samples, requiring at least 10; threshold is max(3 population standard deviations, 0.25 kW).
- Forecast uses least-squares trend over up to 30 samples, five sample steps ahead, floored at zero. This is not a trained ML model.
- History retains 2,000 aggregate records and logs retain 200 entries per mode. CSV fields: mode, timestamp, power_kw, session_kwh. Physical integration uses browser receipt time, not device sample time. Simulation continues in background when physical view is selected unless paused.
