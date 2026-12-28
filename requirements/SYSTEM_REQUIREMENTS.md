# APAC System Requirements Register

**Status:** Draft; not baselined. Initial requirements reflect the current concept. TBD values must be resolved before design freeze.

| ID | Requirement | Verification | Acceptance criterion | State |
|---|---|---|---|---|
| SYS-REQ-001 | APAC shall use an RP2040 Zero as its primary processing module. | Inspection | Installed module matches the selected exact variant. | Selected |
| SYS-REQ-002 | The core PCB shall provide barometric pressure sensing using a BMP280. | Inspection/test | Correct device is populated and communicates on the documented bus. | Draft |
| SYS-REQ-003 | The core PCB shall provide inertial sensing using an MPU6050. | Inspection/test | Device returns valid accelerometer and gyroscope data. | Draft |
| SYS-REQ-004 | APAC shall provide interfaces for replaceable peripheral modules. | Inspection/test | Every released interface has a controlled pinout and passes interface tests. | Draft |
| SYS-REQ-005 | APAC shall provide a documented programming/debug method. | Demonstration | Firmware can be programmed and debug output accessed using the documented procedure. | Draft |
| SYS-REQ-006 | Firmware shall monitor input supply voltage. | Test | Measurement error is within a tolerance defined after circuit design. | TBD |
| SYS-REQ-007 | Sensor samples shall be timestamped using a documented timebase. | Test/inspection | Timebase, resolution and rollover behaviour are documented and tested. | Draft |
| SYS-REQ-008 | Firmware shall detect and report sensor communication failures. | Test | Injected fault produces the specified error state/event. | Draft |
| SYS-REQ-009 | Hardware and firmware revisions used in a test shall be identifiable. | Inspection | Revision identifiers are recorded with each test. | Draft |
| SYS-REQ-010 | The selected data path shall preserve data integrity to defined criteria. | Test | Loss/corruption criteria are met after storage design is selected. | TBD |
| SYS-REQ-011 | External connector pinouts shall be controlled in the ICD. | Inspection | Every connector has reviewed pin table and mating-part definition. | Draft |
| SYS-REQ-012 | APAC shall have defined responses to detected power and sensor faults. | Analysis/test | Fault cases and responses are specified and verified before release. | TBD |

## Open system parameters

Exact RP2040 Zero variant and pin availability; BMP280/MPU6050 bus, addresses, ranges and rates; GNSS/radio/storage selections; supply input range and battery chemistry; current budget; temperature and vibration envelope; board dimensions/mass; telemetry range/rate; sampling rates; data format; recovery-system interface; and all quantitative acceptance limits.

Do not silently fill these values with assumptions. Resolve them through requirements review and record the rationale.

## Traceability
Link each requirement to one or more verification cases in [Verification Plan](../verification/VERIFICATION_PLAN.md). A requirement is not verified until evidence is recorded.

## Revision history
| Revision | Date | Change |
|---|---|---|
| 0.1 | 2026-12-28 | Initial draft from current APAC concept |