# Technical architecture and hardware roadmap

## Implemented
Synthetic telemetry -> correlation rules -> state machine (monitoring / countdown / cancelled / queued / sent) -> local mock acknowledgement -> availability/capability filter + Haversine ranking -> simulated notifications and schematic corridor. JSON export includes time, ID, location provenance, phase and event record. The queue lives in memory (not a real store-and-forward server).

## Proposed hardware (not built)
ESP32 development board + IMU (MPU6050 for early bench experiments only; select crash-appropriate IMU range for validation), GNSS receiver (e.g. NEO-6M prototype module), compatible LTE modem with SIM, buzzer, cancel button, regulated power/battery backup, protected enclosure. I2C for IMU, UART for GNSS, a separate compatible UART for modem, GPIO for button and buzzer driver. Use board-specific datasheets to confirm logic levels, UART availability, pullups, power and modem peak current. Do not connect a vehicle electrical system without protected, qualified design. Initial bench prototype must use an isolated supply and mock data; no intentional crashes.

Proposed wiring blocks:
- IMU -> I2C SDA/SCL -> ESP32 (3.3 V logic; module-specific supply)
- GNSS TX/RX <-> ESP32 UART (verify logic level)
- LTE modem TX/RX <-> separate ESP32 UART (level translation and separate supply if required)
- Cancel button -> GPIO input with pull-up, debounced
- GPIO -> transistor/driver -> buzzer (rated components)
- Protected supply + backup -> board and modules, common reference as specified

Future backend: authenticated device ID, encrypted incident message, durable device queue, idempotent event ID, acknowledgements/retries, responder console and audit trail. Dispatch staff confirm resource availability, destination and routing; clinical teams make clinical decisions. Traffic police approval and interlocks would precede any signal requests. Only minimum event location data is transmitted; event retention policy, access roles and consent required.

## Indicative cost assumption (not supplier quotes)
ESP32 INR 350-500; bench IMU INR 100-180; GNSS INR 350-600; LTE module INR 1,200-2,500; button and buzzer INR 100; enclosure/power INR 300-500. Total INR 2,400-4,380, excluding installation, validation, cellular service, crash-grade sensors and backend operations. Validate sourcing before procurement.

## Pilot plan
1. Bench replay labeled crash/non-crash traces; measure detection and false positives by scenario and vehicle type; verify GNSS quality, power failover, queue persistence and cancellation accessibility.
2. Controlled non-crash driving, rain/night and poor-coverage tests; use consented participants and independent safety supervision. Never stage a collision for a student demo.
3. Sandbox integration with a consenting ambulance provider; compare notification-to-ack time and suitable-resource assignment to current process. Evaluate uptime, false dispatches, missed events, cost, accessibility and privacy. Assess roads/rural coverage separately.
4. Deploy only after validation, authority approvals, legal/privacy review, secure hardware and human override. No claimed clinical impact until evaluated.
