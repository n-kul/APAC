# APAC Verification Plan

**Status:** Draft. Quantitative limits marked TBD must be set before the associated test is run.

## Methods
- **Inspection:** Review physical or documentary conformity.
- **Analysis:** Calculation, simulation or engineering analysis.
- **Demonstration:** Show operation under defined conditions.
- **Test:** Measure behaviour using a defined procedure and equipment.

## Initial test register
| Test ID | Requirement | Test | Method | Acceptance criterion | State |
|---|---|---|---|---|---|
| VTP-001 | SYS-REQ-001 | Controller identity/assembly | Inspection | Correct exact RP2040 Zero variant installed and retained | Planned |
| VTP-002 | SYS-REQ-002 | BMP280 communication/plausibility | Test | Device responds; readings plausible and stable in controlled conditions | Planned |
| VTP-003 | SYS-REQ-003 | MPU6050 communication/axis check | Test | Device responds; static gravity and controlled rotation produce expected axes | Planned |
| VTP-004 | SYS-REQ-004, 011 | Connector continuity/pinout | Inspection/test | Every pin matches released ICD; no unintended shorts | Planned |
| VTP-005 | SYS-REQ-005 | Programming/debug access | Demonstration | Programming and debug follow documented procedure | Planned |
| VTP-006 | SYS-REQ-006 | Supply measurement accuracy | Test | Error within defined tolerance | Blocked: TBD |
| VTP-007 | SYS-REQ-008 | Sensor communication fault handling | Test | Injected fault produces specified error state/event | Planned |
| VTP-008 | SYS-REQ-009 | Revision identification | Inspection | Hardware and firmware revisions recorded with test | Planned |
| VTP-009 | SYS-REQ-010 | Storage/data integrity | Test | Defined loss/corruption criteria met after storage design | Blocked: TBD |
| VTP-010 | SYS-REQ-012 | Power/sensor fault response | Analysis/test | Defined fault cases produce specified responses | Blocked: TBD |

## Test record template
- Test ID / title:
- Date, operator, reviewer:
- Related requirement IDs:
- Hardware revision:
- Firmware commit/tag:
- Equipment and calibration status:
- Setup and environmental conditions:
- Procedure:
- Expected result and acceptance criterion:
- Measured results:
- Evidence links:
- Outcome: Pass / Fail / Inconclusive
- Anomalies / issue IDs / retest:
- Reviewer sign-off:

## Initial bring-up sequence
1. Inspect assembly, polarity, soldering, connector orientation and visible defects.
2. With external modules disconnected, check for shorts between rails and ground.
3. Apply current-limited bench power using the defined input method; monitor rails and current.
4. Confirm RP2040 programming and reset.
5. Verify onboard sensor supply and bus communication.
6. Check sensor identity and basic measurement plausibility.
7. Test external interfaces individually using known-good modules and the released ICD.
8. Exercise fault handling and reset/recovery paths.
9. Record results and anomalies before system integration.

Do not connect flight hardware or recovery loads during initial bench bring-up. A test only passes when its acceptance criterion is met and evidence is recorded. A missing criterion means the test is not ready for pass/fail disposition.