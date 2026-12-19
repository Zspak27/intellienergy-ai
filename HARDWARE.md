# Hardware integration (untested on physical devices)
Use an isolated development network and a certified energy meter; do not wire mains yourself. Configure device credentials independently for each authorized device.

```sh
cd backend
python -m venv .venv
source .venv/bin/activate # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DEVICE_KEYS='{"meter01":"replace-with-long-random-device-secret"}'
export READ_TOKEN='replace-with-different-long-random-reader-secret'
python server.py
```
Gateway listens on loopback HTTP 8765 and WebSocket 8766. Set UI_ORIGIN to the exact frontend origin. For remote hardware use a properly configured TLS reverse proxy or secure tunnel; do not expose development server directly. MQTT optional: set MQTT_HOST, MQTT_PORT (default 8883), MQTT_USER, MQTT_PASSWORD before startup; use broker TLS certificate and per-device ACLs. Publish non-retained JSON to energy/meter01/telemetry, with id, voltage (V), current (A), power (W), token. WebSocket accepts same JSON. HTTP POST /telemetry uses Authorization: Bearer device-secret and JSON without token. In browser select physical mode, enter gateway URL and READ_TOKEN, connect. Registration alone never marks a device online.

ESP32: use ESP-IDF or Arduino MQTT client with trusted CA, broker credentials and a certified meter interface; read actual meter registers using vendor documentation, serialize fields above, publish every 5 seconds. Raspberry Pi: use vendor meter driver and the supplied Python bridge, which accepts measured JSON from stdin. No specific meter driver is bundled because hardware model is unspecified. Never publish synthetic samples using production credentials. Disconnect source and confirm offline after 30 seconds. Hardware connectivity and sensor accuracy require independent validation.
