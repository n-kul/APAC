# APAC Controller-Module Risk Register

**Status:** Initial draft. Risks are limited to APAC's own design and its interfaces. Host-platform risks will be tracked separately once the CubeSat/CanSat direction is selected.

| ID | Risk | Likelihood | Consequence | Mitigation/action | Owner | State |
|---|---|---|---|---|---|---|
| RISK-001 | RP2040 Zero pin conflicts with onboard functions or intended host interfaces | Medium | High | Confirm exact variant; create complete pin map before routing | TBD | Open |
| RISK-002 | APAC connector pinout/mating mismatch damages the module or host equipment | Medium | High | Complete ICD; verify drawings, pin 1 and continuity | TBD | Open |
| RISK-003 | BMP280 affected by enclosure pressure, airflow or local heating | Medium | Medium | Review pressure exposure and thermal placement; test in representative mounting | TBD | Open |
| RISK-004 | MPU6050 affected by mounting compliance, axis error or vibration | Medium | High | Rigid mounting, axis documentation, calibration and vibration evaluation | TBD | Open |
| RISK-005 | APAC input transient/brownout resets controller or corrupts data | Medium | High | Define module input range, protection, decoupling and brownout response; test under load | TBD | Open |
| RISK-006 | APAC connector disengagement/cable damage under vibration | Medium | High | Select suitable retention, strain relief and mechanical checks | TBD | Open |
| RISK-007 | Onboard sensor bus lockup or communication fault is not handled | Medium | Medium | Timeouts, bus recovery, fault reporting and fault-injection tests | TBD | Open |
| RISK-008 | Host-interface requirements change after APAC connector design is frozen | Medium | Medium | Keep host functions unallocated until reviewed; define a stable, documented interface and manage changes | TBD | Open |
| RISK-009 | Fabrication/assembly defect delays APAC bring-up | Medium | Medium | ERC/DRC, footprint/drawing review and incoming inspection | TBD | Open |
| RISK-010 | APAC bench success is mistaken for host-platform or flight qualification | Medium | High | State module-level verification limits; require separate host integration and safety review | TBD | Open |

Each active risk needs a named owner, mitigation, trigger/contingency and review date. A risk is not closed merely because an action was proposed; record closure evidence or explicit disposition.
