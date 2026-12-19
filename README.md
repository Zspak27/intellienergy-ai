
# IntelliEnergy AI v1.0

### Intelligent IoT Energy Monitoring and Automated Optimisation Platform

![Version](https://img.shields.io/badge/version-1.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-Functional_Prototype-teal)
![Platform](https://img.shields.io/badge/platform-Web-orange)
![Hardware](https://img.shields.io/badge/hardware-validation_pending-yellow)

## Live Demonstration

**Access the application:**

https://intellienergy-ai.netlify.app/

## Project Overview

IntelliEnergy AI is an open-source, browser-based energy intelligence platform designed to demonstrate intelligent IoT energy monitoring, statistical anomaly detection, analytical demand forecasting and automated energy optimisation recommendations.

The platform provides a responsive industrial-style dashboard for monitoring electricity consumption, analysing energy demand, managing IoT device records and identifying potential energy efficiency opportunities.

The application maintains separate simulation and physical hardware operating modes to distinguish synthetic telemetry from authenticated gateway data.

## Core Features

- Real-time simulated energy consumption monitoring
- Voltage, current and electrical power monitoring
- Electricity cost estimation
- Individual IoT device monitoring
- IoT device registration
- Historical energy demand visualisation
- Statistical anomaly detection
- Abnormal consumption alerts
- Configurable automation thresholds
- Analytical energy demand forecasting
- Energy efficiency recommendations
- Baseline versus current demand comparison
- Projected electricity savings calculation
- Device connection and disconnection monitoring
- Timestamped incident and automation activity logs
- Downloadable CSV telemetry reports
- Interactive simulation controls
- Responsive web dashboard

## Operating Modes

### Simulation Mode

Simulation mode provides an interactive demonstration using synthetic energy telemetry.

Users can:

- Monitor simulated energy consumption.
- Inject abnormal energy demand.
- Configure consumption thresholds.
- Register additional device records.
- Simulate device disconnection and reconnection.
- Analyse historical and forecast demand.
- Export telemetry reports.

Newly registered device records remain offline until telemetry is available.

Simulation results do not represent actual industrial equipment or commercial operations.

### Physical Hardware Mode

Physical hardware mode is designed to receive authenticated telemetry through a separately configured hardware gateway.

The application does not generate synthetic fallback readings in physical mode.

Without accepted telemetry, the dashboard displays no connected physical devices and does not calculate projected savings.

Physical hardware validation remains pending.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5 |
| Styling | CSS3 |
| Application logic | JavaScript |
| Backend framework | Python / Flask |
| IoT communication framework | MQTT |
| Real-time communication framework | WebSocket |
| Hardware integration targets | ESP32 and Raspberry Pi |
| Data visualisation | Browser-based charts |
| Reporting | CSV |
| Hosting | Netlify |
| Version control | GitHub |
| Licence | MIT |

## Analytical Methods

### Statistical Anomaly Detection

The application evaluates recent energy demand using statistical mean and standard deviation.

An anomaly is identified when:

    abs(current_power - mean_power) > max(3 * standard_deviation, 0.25)

This method identifies unusual deviations from recent consumption patterns.

### Energy Demand Forecasting

Demand forecasting uses ordinary least squares linear regression.

    Predicted Demand = Intercept + Slope * Time

The forecast estimates future demand based on recent historical samples.

The platform uses transparent statistical analytics rather than a trained machine-learning model.

### Electricity Cost Calculation

    Electricity Cost = Energy Consumption (kWh) * Tariff

### Projected Energy Savings

    Potential Energy Savings =
    max(0, Baseline Demand - Current Demand) * Operating Hours

    Potential Cost Savings =
    Potential Energy Savings * Electricity Tariff

Savings estimates depend on comparable operating conditions, operating hours and electricity tariffs.

Projected savings are not independently verified operational savings.

## System Architecture

    IoT Devices / Simulation Engine
                |
                v
    MQTT / HTTP / WebSocket Integration
                |
                v
    Authenticated Telemetry Gateway
                |
                v
    IntelliEnergy AI Dashboard
                |
                +-- Energy Monitoring
                +-- Statistical Analytics
                +-- Demand Forecasting
                +-- Automation Rules
                +-- Incident Logging
                +-- CSV Reporting

The browser simulation operates independently of the physical hardware gateway.

## Hardware Integration Framework

The hardware integration framework is intended to support:

- ESP32-based energy monitoring devices
- Raspberry Pi telemetry bridges
- MQTT-enabled sensors
- WebSocket communication
- Authenticated telemetry submission
- Device connection status monitoring

Refer to HARDWARE.md for configuration requirements.

Physical hardware connectivity, end-to-end authentication and production reliability require further testing.

## Installation

### Browser Demonstration

1. Clone or download this repository.
2. Locate index.html.
3. Open index.html in a modern web browser.
4. Select Simulation mode.
5. Explore the monitoring and analytics functionality.

No external JavaScript libraries are required for the standalone demonstration.

### Local Web Server

Run the following command from the project directory:

    python -m http.server 8000

Open:

    http://localhost:8000

### Hardware Gateway

The separate Python gateway and hardware integration modules are included in the complete distribution.

Follow HARDWARE.md and DEPLOYMENT.md for dependency installation, gateway configuration and device authentication requirements.

Do not expose gateway credentials in public repositories.

## Project Documentation

| Document | Description |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | System architecture and analytical methods |
| [TESTING.md](TESTING.md) | Reproducible testing procedures |
| [HARDWARE.md](HARDWARE.md) | Hardware integration and configuration |
| [DEPLOYMENT.md](DEPLOYMENT.md) | Deployment instructions |
| [CONTRIBUTORS.md](CONTRIBUTORS.md) | Contribution and development disclosures |
| [CHANGELOG.md](CHANGELOG.md) | Version history |
| [LICENSE](LICENSE) | MIT open-source licence |

## Functional Testing

Manual browser demonstrations have covered:

- Simulated energy monitoring
- Historical demand visualisation
- Demand forecast display
- Statistical anomaly detection
- Automation threshold configuration
- Advisory automation activity logging
- Device registration
- Simulated device disconnection
- Simulated device reconnection
- CSV telemetry export
- Simulation and physical mode separation

These tests demonstrate prototype functionality.

Automated backend testing, physical hardware validation, production security assessment and independent performance benchmarking remain outstanding.

## Potential Application Areas

The platform could be extended for:

- Industrial energy management
- Smart buildings
- Manufacturing facilities
- IoT-enabled infrastructure
- Commercial electricity monitoring
- Intelligent facility management
- Energy efficiency research
- Automated demand management

These are potential application areas, not claims of existing customers or commercial deployments.

## Development Roadmap

- Persistent historical telemetry storage
- Expanded ESP32 firmware integration
- Physical Raspberry Pi integration testing
- Secure MQTT deployment validation
- Enhanced device authentication
- Role-based access control
- Advanced demand forecasting
- Independent performance benchmarking
- Production security hardening
- Real-world pilot validation

## Contributions

Contributions, technical feedback, reproducible test results and hardware integration improvements are welcome.

Potential contributors should:

1. Fork the repository.
2. Create a feature branch.
3. Implement and document improvements.
4. Include reproducible test results.
5. Submit a pull request for review.

Contributors should accurately disclose their engineering contributions and any AI-assisted development.

## Development Transparency

IntelliEnergy AI v1.0 was initially implemented with AI-assisted software development.

Repository publication, configuration and manual browser testing have been performed by the project operator.

The project does not claim independent recognition, verified commercial deployment, physical hardware validation or measured operational savings.

Automation functionality currently provides advisory recommendations and incident logging rather than physical equipment switching.

Data and configuration are retained for the current browser session.

## Licence

This project is distributed under the MIT Licence.

See the LICENSE file for details.

---

**IntelliEnergy AI v1.0**

Intelligent IoT Energy Monitoring and Automated Optimisation Platform

**Monitor. Analyse. Forecast. Optimise.**
