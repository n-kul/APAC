# APAC Development Roadmap

**Status:** Initial planning baseline. Dates and owners remain TBD rather than invented.

## Phase 0 — Definition and planning
- [ ] Confirm mission/use cases and operating envelope.
- [ ] Identify stakeholders, constraints and out-of-scope functions.
- [ ] Assign engineering responsibilities.
- [ ] Review initial risk register.

## Phase 1 — Requirements and PDR
- [ ] Review/baseline system requirements.
- [ ] Confirm exact RP2040 Zero variant.
- [ ] Complete architecture and pin allocation.
- [ ] Assign every connector function and pinout.
- [ ] Define power tree and current budget.
- [ ] Define sampling, timestamps and data requirements.
- [ ] Define verification methods and acceptance criteria.
- [ ] Conduct PDR and record actions.

## Phase 2 — Detailed design and procurement
- [ ] Complete schematic/ERC review.
- [ ] Complete PCB layout/DRC review.
- [ ] Verify footprints and mating parts.
- [ ] Review sensor placement and mechanical constraints.
- [ ] Complete controlled BOM and sourcing.
- [ ] Review power, signal integrity and protection.
- [ ] Release design for fabrication.

## Phase 3 — Manufacturing and bring-up
- [ ] Fabricate and inspect PCB.
- [ ] Assemble core components.
- [ ] Perform unpowered continuity/short checks.
- [ ] Perform current-limited power-on checks.
- [ ] Verify RP2040 programming/debug.
- [ ] Verify BMP280 and MPU6050 communication.
- [ ] Record bring-up evidence and anomalies.

## Phase 4 — Subsystem verification
- [ ] Verify power subsystem.
- [ ] Verify pressure sensing.
- [ ] Verify inertial sensing and axis mapping.
- [ ] Verify each external interface independently.
- [ ] Verify fault detection and recovery behaviour.
- [ ] Verify data handling/storage when implemented.

## Phase 5 — System integration
- [ ] Integrate external modules incrementally.
- [ ] Verify timing, bus sharing and resource use.
- [ ] Verify end-to-end data path.
- [ ] Run integrated fault/endurance tests.
- [ ] Update traceability and risk register.

## Phase 6 — CDR preparation
- [ ] Close or disposition requirements.
- [ ] Assemble verification evidence.
- [ ] Freeze hardware/firmware configuration.
- [ ] Review residual risks and deviations.
- [ ] Release documentation/manufacturing package.
- [ ] Conduct CDR readiness review.

## Milestones
| Milestone | Target | Actual | Owner | Exit evidence | State |
|---|---|---|---|---|---|
| Project definition review | TBD | | TBD | Scope and constraints reviewed | Not started |
| PDR | TBD | | TBD | Review minutes/action closure | Not started |
| Manufacturing release | TBD | | TBD | Reviewed fabrication package | Not started |
| First board bring-up | TBD | | TBD | Bring-up report | Not started |
| Subsystem verification | TBD | | TBD | Test evidence | Not started |
| Integration review | TBD | | TBD | Integration report | Not started |
| CDR readiness | TBD | | TBD | CDR evidence pack | Not started |