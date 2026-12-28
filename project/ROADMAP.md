# APAC Controller-Module Development Roadmap

**Status:** Initial planning baseline. Dates and owners remain TBD rather than invented. This roadmap is for APAC itself, not for a complete CubeSat/CanSat.

## Phase 0 — APAC definition and planning
- [ ] Confirm controller-module functions and non-functions.
- [ ] Record intended host contexts without selecting CubeSat or CanSat prematurely.
- [ ] Identify APAC constraints and operating envelope.
- [ ] Assign engineering responsibilities.
- [ ] Review initial APAC risk register.

## Phase 1 — Requirements and PDR
- [ ] Review/baseline APAC requirements.
- [ ] Confirm exact RP2040 Zero variant.
- [ ] Complete internal architecture and pin allocation.
- [ ] Assign actual functions to all APAC connectors.
- [ ] Define APAC input power, regulation and current budget.
- [ ] Define onboard sensor sampling, timestamps and data outputs.
- [ ] Define verification methods and acceptance criteria.
- [ ] Conduct APAC PDR and record actions.

## Phase 2 — Detailed design and procurement
- [ ] Complete APAC schematic/ERC review.
- [ ] Complete PCB layout/DRC review.
- [ ] Verify footprints and mating connector parts.
- [ ] Review sensor placement and mechanical constraints.
- [ ] Complete APAC BOM and sourcing.
- [ ] Review power, signal integrity and protection.
- [ ] Release APAC design for fabrication.

## Phase 3 — Manufacturing and bring-up
- [ ] Fabricate and inspect APAC PCB.
- [ ] Assemble core components.
- [ ] Perform unpowered continuity/short checks.
- [ ] Perform current-limited power-on checks.
- [ ] Verify RP2040 programming/debug.
- [ ] Verify BMP280 and MPU6050 communication.
- [ ] Record bring-up evidence and anomalies.

## Phase 4 — APAC verification
- [ ] Verify local power subsystem.
- [ ] Verify pressure sensing.
- [ ] Verify inertial sensing and axis mapping.
- [ ] Verify each APAC host/expansion interface independently.
- [ ] Verify local fault detection and response.
- [ ] Verify controller data output and firmware behaviour.

## Phase 5 — APAC module integration
- [ ] Integrate APAC hardware and firmware.
- [ ] Verify timing, bus sharing and resource use.
- [ ] Verify defined host-interface data path using test fixtures.
- [ ] Run module-level fault/endurance tests.
- [ ] Update traceability and risk register.

## Phase 6 — APAC CDR preparation
- [ ] Close or disposition APAC requirements.
- [ ] Assemble APAC verification evidence.
- [ ] Freeze APAC hardware/firmware configuration.
- [ ] Review residual risks and deviations.
- [ ] Release APAC documentation/manufacturing package.
- [ ] Conduct APAC CDR readiness review.

## Future host-platform activity (separate project scope)
- [ ] Decide CubeSat or CanSat direction.
- [ ] Define mission and platform-level requirements.
- [ ] Allocate GNSS, telemetry, payload, storage, power and other functions to platform subsystems.
- [ ] Define host-to-APAC interfaces.
- [ ] Create platform-level architecture, BOM, risk register and verification plan.
- [ ] Verify APAC in the selected host configuration.

## APAC milestones
| Milestone | Target | Actual | Owner | Exit evidence | State |
|---|---|---|---|---|---|
| APAC definition review | TBD | | TBD | Scope and constraints reviewed | Not started |
| APAC PDR | TBD | | TBD | Review minutes/action closure | Not started |
| APAC manufacturing release | TBD | | TBD | Reviewed fabrication package | Not started |
| First board bring-up | TBD | | TBD | Bring-up report | Not started |
| APAC verification complete | TBD | | TBD | Test evidence | Not started |
| APAC integration review | TBD | | TBD | Integration report | Not started |
| APAC CDR readiness | TBD | | TBD | CDR evidence pack | Not started |