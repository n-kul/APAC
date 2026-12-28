# APAC Engineering Decision Log

Record decisions that affect requirements, architecture, interfaces, safety, cost or schedule.

| ID | Date | Decision | Rationale | Follow-up | State |
|---|---|---|---|---|---|
| DEC-001 | 2026-12-28 | Use RP2040 Zero as primary processing module for current core-board concept. | Current project direction. | Confirm exact variant, pin map and mechanical footprint. | Recorded |
| DEC-002 | 2026-12-28 | Integrate BMP280 and MPU6050 on core PCB. | Keep primary pressure and inertial sensing onboard. | Verify pressure exposure, thermal placement, rigid IMU mounting and bus configuration. | Recorded |
| DEC-003 | 2026-12-28 | Use external connectors for replaceable peripherals. | Preserve module flexibility. | Complete pinouts and mating parts in ICD. | Recorded |
| DEC-004 | 2026-12-28 | Use vertical JST-XH PCB headers in current layout. | Vertical variant selected instead of horizontal. | Verify exact part numbers, mating housing, pin count, clearance and pin 1. | Recorded |
| DEC-005 | 2026-12-28 | Omit buzzer from current PCB direction. | Removed from this revision. | Revisit only through documented change. | Recorded |
| DEC-006 | 2026-12-28 | Define APAC as a standalone controller module, not a complete CubeSat/CanSat flight computer or avionics stack. | APAC is intended to be the base controller used by a future CubeSat or CanSat; host-platform selection and peripheral allocation remain undecided. | Keep GNSS, telemetry, payload, platform storage, recovery and complete vehicle power outside APAC baseline unless explicitly allocated later. Maintain separate host-system requirements and architecture. | Recorded |

## Decision template
### DEC-___ — Title
- Date / status:
- Context:
- Options considered:
- Decision and rationale:
- Affected requirements/interfaces:
- Risks and trade-offs:
- Verification impact:
- Owner/reviewer:
