# Aleon Wind Tunnel

A compact, instrumented educational wind-tunnel project for observing airflow behaviour and comparing simple test articles.

**Project status:** Preliminary design / documentation stage. Dimensions and component choices below are the current concept, not verified performance.

## Current concept

- Test-section / overall envelope target: **700 × 300 × 300 mm** (70 × 30 × 30 cm).
- Printed hexagonal-cell flow straightener.
- ESP32-based standalone measurement and display system.
- HX711 load-cell interface for the test-article force measurement.
- Pitot tube for airflow-pressure measurements.
- 3.5-inch ILI9488 display.
- Python plotting may be used for optional post-processing; the preferred instrument is usable without a PC.

## Repository map

- [Design overview](docs/design/design-overview.md)
- [Instrumentation](docs/electronics/instrumentation.md)
- [Preliminary bill of materials](hardware/bom/preliminary-bom.csv)
- [Test and validation plan](docs/testing/test-plan.md)

## Design principles

1. Keep the airflow path mechanically simple and accessible.
2. Separate sensor wiring and electronics from the test section.
3. Record raw readings, units, calibration status, and test conditions.
4. Treat measurements as comparative until calibration and uncertainty are established.
5. Make the instrument usable locally, without requiring a computer.

## Safety

Use guarded moving parts, secure test articles, low-voltage electronics, and a stable bench installation. Do not place hands or loose objects in moving airflow equipment. Establish safe operating limits for the selected fan and electrical supply before operation.

## Status

No dimensions, fan operating point, sensor calibration, or measurement accuracy are claimed as validated. See the documentation and update it as parts are selected and tested.

---

© 2026 Aleon. All rights reserved.
