# IntelliEnergy AI v1.0
Intelligent IoT Energy Monitoring and Automated Optimisation Platform. MIT licensed. AI-assisted initial implementation; no verified commercial deployments or physical hardware tests.

Open index.html in a modern browser for the synthetic demonstration. No dependencies or external CDN. For local gateway access serve with `python -m http.server 8000` and open http://localhost:8000. See HARDWARE.md for gateway setup. Simulation runs one virtual minute per two real seconds. Registered devices remain offline until telemetry is available (simulation registry additions are placeholders). Data and configuration are session-only. Automation logs advisory actions, not physical switching. Currency is user-defined. Forecast and savings are estimates, not measured outcomes.

See ARCHITECTURE.md, TESTING.md, DEPLOYMENT.md and CONTRIBUTORS.md.
