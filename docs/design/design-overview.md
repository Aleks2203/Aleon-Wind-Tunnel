# Design overview

## Purpose

Build a small educational wind tunnel that can produce repeatable airflow through a defined test region and measure selected forces and airflow-related quantities.

## Envelope

The current packaging target is 700 mm long × 300 mm wide × 300 mm high. This is a preliminary overall envelope; the exact lengths of inlet, settling region, contraction, test section, and outlet remain to be dimensioned.

## Airflow path

Conceptual order:

1. Inlet and protective guard.
2. Flow-conditioning region.
3. Printed hexagonal-cell straightener.
4. Test region with removable article mount.
5. Outlet / fan arrangement, to be finalized after the airflow layout is evaluated.

The straightener is intended to reduce large-scale swirl and improve flow uniformity. Its geometry and pressure loss require experimental evaluation; no performance is assumed.

## Measurement concept

- A load cell and HX711 measure the reaction force at the test-article mount.
- A Pitot tube provides a differential-pressure measurement concept for estimating flow speed after calibration.
- An ESP32 collects readings, applies documented calibration factors, and presents values on a 3.5-inch ILI9488 display.
- Optional Python tools can plot exported data, but the basic instrument should work standalone.

## Mechanical design decisions still open

- Fan type, placement, guard, and electrical rating.
- Internal duct transitions and exact test-section dimensions.
- Straightener cell dimensions, material, and mounting.
- Test-article mounting geometry and load-cell range.
- Access panels, sealing, and vibration isolation.

## Validation

Do not treat displayed values as calibrated measurements until sensor zeroing, calibration, repeatability, and uncertainty have been assessed. See [test plan](../testing/test-plan.md).
