# APAC Controller-Module Verification Plan

**Status:** Draft. This plan verifies APAC itself. It does not qualify a complete CubeSat/CanSat or host-platform integration. Quantitative limits marked TBD must be set before the associated test is run.

## 1. Methods
- **Inspection:** Review physical or documentary conformity.
- **Analysis:** Calculation, simulation or engineering analysis.
- **Demonstration:** Show operation under defined conditions.
- **Test:** Measure behaviour using a defined procedure and equipment.

## 2. Initial APAC test register

| Test ID | Requirement | Test | Method | Acceptance criterion | State |
|---|---|---|---|---|---|
| VTP-001 | SYS-REQ-001 | Controller identity/assembly | Inspection | Correct exact RP2040 Zero variant installed and retained | Planned |
| VTP-002 | SYS-REQ-002 | BMP280 communication/plausibility | Test | Device responds; readings plausible and stable in controlled conditions | Planned |
| VTP-003 | SYS-REQ-003 | MPU6050 communication/axis check | Test | Device responds; static gravity and controlled rotation produce expected axes | Planned |
| VTP-004 | SYS-REQ-004, 011 | APAC connector continuity/pinout | Inspection/test | Every pin matches released APAC ICD; no unintended shorts | Planned |
| VTP-005 | SYS-REQ-005 | Programming/debug access | Demonstration | Programming and debug follow documented procedure | Planned |
| VTP-006 | SYS-REQ-006 | APAC input range and regulation | Test | Operation and rail values remain within approved limits | Blocked: TBD |
| VTP-007 | SYS-REQ-008 | Onboard sensor communication fault handling | Test | Injected fault produces specified error state/event | Planned |
| VTP-008 | SYS-REQ-009 | Revision identification | Inspection | APAC hardware and firmware revisions recorded with test | Planned |
| VTP-009 | SYS-REQ-010 | Host-interface data transfer | Test | Defined data format and interface behaviour meet approved criteria | Blocked: TBD |
| VTP-010 | SYS-REQ-012 | APAC local power/sensor fault response | Analysis/test | Defined local fault cases produce specified responses | Blocked: TBD |

## 3. Test record template

- Test ID / title:
- Date, operator, reviewer:
- Related requirement IDs:
- APAC hardware revision:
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

## 4. Initial APAC bring-up sequence

1. Inspect assembly, polarity, soldering, connector orientation and visible defects.
2. With external connections disconnected, check for shorts between rails and ground.
3. Apply current-limited bench power using the defined APAC input method; monitor rails and current.
4. Confirm RP2040 programming and reset.
5. Verify onboard sensor supply and bus communication.
6. Check sensor identity and basic measurement plausibility.
7. Test each APAC connector independently using a breakout or known-good interface fixture and the released ICD.
8. Exercise local firmware fault handling and reset behaviour.
9. Record results and anomalies.

Do not connect flight hardware or recovery loads during initial bench bring-up. Host-platform integration tests are a separate verification activity after the host architecture and interfaces are defined. A test only passes when its acceptance criterion is met and evidence is recorded.
