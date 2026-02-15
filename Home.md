# EV5 Telemetry System Wiki

Welcome to the EV5 telemetry system documentation. This wiki covers everything from getting started to advanced system architecture.

## Quick Start

New to the team? Start here:
1. [[Onboarding Guide|Onboarding]] - Get set up in 4 weeks
2. [[Build & Flash Guide|Build]] - Build and deploy firmware
3. [[Architecture Overview|Architecture]] - Understand the system

## Core Documentation

### Getting Started
- [[README|Home]] - Project overview and quick start
- [[Onboarding Guide|Onboarding]] - New member onboarding (4 weeks)
- [[Build & Flash Guide|Build]] - Compilation and deployment

### System Design
- [[Architecture|Architecture]] - High-level system design
- [[Design Decisions|Decisions]] - Why we made each choice
- [[DBC Decoding Guide|DBC-Guide]] - Understanding CAN signals

### Testing & Validation
- [[Testing Procedures|Test]] - Complete test suite
- Unit Tests (see `test/unit_tests.cpp`)

### Data & Visualization
- [[Marple Setup|Marple-Setup]] - Data visualization platform
- [[InfluxDB Integration|Marple-Setup#step-1-install-influxdb]] - Time-series database

### Hardware Integration
- [[HaLow WiFi Analysis|HaLow]] - 802.11ah evaluation
- [[HaLow Integration Plan|HaLow-Integration]] - 14-day deployment guide

## File Organization

```
ev5-telemetry/
├── docs/              # All documentation (this wiki mirrors these)
├── src/               # Firmware source code
├── lib/               # Libraries
├── pit/               # Pit-side tools
├── test/              # Test scripts
└── tools/             # Build utilities
```

## Common Tasks

### Build Firmware
```bash
./tools/flash.sh
```

### Run Tests
```bash
python test/can_injector.py --scenario accel
python pit/range_test.py --port /dev/ttyUSB0
```

### Generate CAN Decoder
```bash
python tools/dbc_parser.py DBC/ev4.dbc lib/CANDecoder/
```

## Team Contacts

- **DAQ Lead**: [your name here]
- **Slack**: #daq channel
- **Issues**: Use GitHub Issues for bugs/features

## Contributing

See [[Onboarding Guide|Onboarding#week-3-first-real-contribution]] for contribution guidelines.

---

**Last Updated**: February 2026  
**Firmware Version**: v1.0.0  
**Competition**: FSAE 2026 Season
