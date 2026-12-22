# IntelliEnergy AI — Hardware integration

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: https://github.com/Zspak27/intellienergy-ai/blob/main/index.html. Static review only; runtime tests and applicant authorship are not established by this document.

Current interface: HTTP(S) GET /devices on the configured gateway origin, with Authorization: Bearer <read token>. Expected response is an array of records with id, voltage (V), current (A), power (W), t (epoch milliseconds) and online flag. The browser polls about every two seconds, with a four-second request timeout. It does not independently authenticate the originating sensor.

Proposed integration: certified energy meter or low-voltage sensor → ESP32/Raspberry Pi → authenticated MQTT broker → gateway → browser. Implement the gateway separately; use TLS, scoped tokens, CORS allowlisting, device registration, replay prevention and freshness expiry. Never expose write credentials in HTML. Use qualified personnel for mains equipment; begin with safe low-voltage test data. No physical switching is authorised by this prototype.

Acceptance: capture genuine device identifiers and timestamps, compare readings to a reference meter, test stale data and disconnects, and retain original logs. Hardware validation pending.
