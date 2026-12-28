# APAC Risk Register

**Status:** Initial draft. Review during engineering syncs and after major design changes or test anomalies.

| ID | Risk | Likelihood | Consequence | Mitigation/action | Owner | State |
|---|---|---|---|---|---|---|
| RISK-001 | RP2040 Zero pin conflicts with onboard functions or peripherals | Medium | High | Confirm exact variant; create complete pin map before routing | TBD | Open |
| RISK-002 | Connector pinout/mating mismatch damages modules or prevents operation | Medium | High | Complete ICD; verify drawings, pin 1 and continuity | TBD | Open |
| RISK-003 | BMP280 affected by enclosure pressure, airflow or local heating | Medium | Medium | Review pressure exposure and thermal placement; test in representative enclosure | TBD | Open |
| RISK-004 | MPU6050 affected by mounting compliance, axis error or vibration | Medium | High | Rigid mounting, axis documentation, calibration and vibration evaluation | TBD | Open |
| RISK-005 | Supply transient/brownout resets controller or corrupts data | Medium | High | Define power budget, protection, decoupling and brownout response; test under load | TBD | Open |
| RISK-006 | Connector disengagement/cable damage under vibration | Medium | High | Select suitable retention, strain relief and mechanical checks | TBD | Open |
| RISK-007 | Sensor bus lockup or communication fault is not handled | Medium | Medium | Timeouts, bus recovery, fault reporting and fault-injection tests | TBD | Open |
| RISK-008 | Late GNSS/radio/storage selection invalidates interfaces | Medium | Medium | Select modules early; control substitutions in ICD/BOM | TBD | Open |
| RISK-009 | Fabrication/assembly defect delays bring-up | Medium | Medium | ERC/DRC, footprint/drawing review and incoming inspection | TBD | Open |
| RISK-010 | Bench success is mistaken for flight qualification | Medium | High | Maintain verification gates and separate environmental/integration/safety review | TBD | Open |

Each active risk needs a named owner, mitigation, trigger/contingency and review date. A risk is not closed merely because an action was proposed; record closure evidence or explicit disposition.