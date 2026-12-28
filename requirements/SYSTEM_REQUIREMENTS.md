# APAC Controller-Module Requirements Register

**Status:** Draft; not baselined. These requirements apply to APAC itself, not to a complete CubeSat/CanSat.

## 1. Product boundary

APAC is an RP2040 Zero-based controller module with an onboard BMP280 and MPU6050 in the current hardware concept. Host-platform functions such as GNSS, telemetry, payload, platform storage, recovery/deployment and complete vehicle power distribution are outside the current APAC scope unless explicitly allocated by a later decision.

| ID | Requirement | Verification | Acceptance criterion | State |
|---|---|---|---|---|
| SYS-REQ-001 | APAC shall use an RP2040 Zero as its primary processing module. | Inspection | Installed module matches the selected exact variant. | Selected |
| SYS-REQ-002 | APAC shall provide onboard barometric pressure sensing using a BMP280. | Inspection/test | Correct device is populated and communicates on the documented bus. | Draft |
| SYS-REQ-003 | APAC shall provide onboard inertial sensing using an MPU6050. | Inspection/test | Device returns valid accelerometer and gyroscope data. | Draft |
| SYS-REQ-004 | APAC shall provide documented electrical interfaces for connection to a host platform or approved expansion modules. | Inspection/test | Each released connector has a controlled pinout and passes its interface test. | Draft |
| SYS-REQ-005 | APAC shall provide a documented programming/debug method. | Demonstration | Firmware can be programmed and debug output accessed using the documented procedure. | Draft |
| SYS-REQ-006 | APAC shall operate within a defined input-voltage range. | Test | Operation is maintained across the approved range without exceeding component ratings. | TBD |
| SYS-REQ-007 | APAC firmware shall timestamp onboard sensor samples using a documented timebase. | Test/inspection | Timebase, resolution and rollover behaviour are documented and tested. | Draft |
| SYS-REQ-008 | APAC firmware shall detect and report onboard sensor communication failures. | Test | Injected fault produces the specified error state/event. | Draft |
| SYS-REQ-009 | Hardware and firmware revisions used in an APAC test shall be identifiable. | Inspection | Revision identifiers are recorded with each test. | Draft |
| SYS-REQ-010 | APAC shall provide a documented method for transferring controller data through its defined host interface(s). | Test | Data format and interface behaviour meet criteria defined after interface selection. | TBD |
| SYS-REQ-011 | APAC external connector pinouts shall be controlled in the ICD. | Inspection | Every populated connector has a reviewed pin table and mating-part definition. | Draft |
| SYS-REQ-012 | APAC shall have defined responses to detected local power and onboard sensor faults. | Analysis/test | Fault cases and responses are specified and verified before release. | TBD |

## 2. Open APAC parameters

Exact RP2040 Zero variant and pin availability; BMP280/MPU6050 bus, addresses, ranges and rates; actual connector functions and pinouts; local input-voltage range, regulation and protection; current budget; module temperature/vibration envelope; board dimensions/mass; data interface and format; sampling rates; and quantitative acceptance limits.

## 3. Explicitly outside current APAC baseline

GNSS receiver selection and navigation solution; telemetry radio and link budget; mission payload; host-platform storage architecture; complete CubeSat/CanSat power distribution; deployment/recovery systems; and platform-level mission sequencing. These belong to the future host-platform design unless later allocated to APAC through formal scope change.

## 4. Traceability

Link each requirement to one or more verification cases in [Verification Plan](../verification/VERIFICATION_PLAN.md). A requirement is not verified until evidence is recorded.

## 5. Revision history

| Revision | Date | Change |
|---|---|---|
| 0.1 | 2026-12-28 | Initial controller-module requirements draft |
| 0.2 | 2026-12-28 | Clarified APAC versus host-platform boundary |