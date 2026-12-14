# Instrumentation

## Controller and display

The intended controller is an ESP32. The local user interface is planned around a 3.5-inch ILI9488 display. The display should show live readings, units, sensor status, and whether calibration data are loaded.

## Force measurement

A load cell is read through an HX711 amplifier/ADC module.

Record:
- Load-cell model and rated capacity once selected.
- Wiring and excitation details from the manufacturer's documentation.
- Zero offset and calibration factor.
- Calibration date and reference masses / method.
- Repeatability and observed drift.

The mount must avoid unintended contact or friction that would bypass the sensor. Keep the load cell within its specified loading conditions.

## Airflow pressure

A Pitot tube is planned as the airflow measurement probe. The pressure-sensor range and interface are not yet selected. The final implementation must use a suitable differential-pressure sensor and follow its datasheet.

A Pitot reading is not automatically a reliable airspeed value: probe alignment, pressure range, density assumptions, leakage, and flow quality matter. Document the conversion model and calibration before displaying derived speed.

## Firmware behaviour

The firmware should:
- Sample sensors at a documented rate.
- Apply tare/zero and calibration values transparently.
- Display raw and processed readings distinctly.
- Flag disconnected, saturated, or implausible sensor readings.
- Keep units visible.
- Avoid presenting uncalibrated values as certified results.

## Pin map and electrical design

**TBD.** Add a pin-assignment table, power budget, wiring diagram, connector details, and display-library choice after the exact modules are selected. Do not infer pin compatibility from module names alone.
