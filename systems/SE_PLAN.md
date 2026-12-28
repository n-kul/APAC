# APAC Systems Engineering Plan

**Status:** Draft. This plan applies to the APAC controller module, not to a complete CubeSat, CanSat or vehicle avionics system.

## 1. Product boundary and purpose

APAC is a reusable controller module intended to provide processing and onboard sensing for a future host platform. The host platform may be a CubeSat or CanSat; that choice is not yet made.

The current APAC baseline is an RP2040 Zero carrier board with onboard BMP280 and MPU6050 sensors. APAC's scope includes its controller hardware, local sensing, local power/reset needs, firmware foundation and documented interfaces.

GNSS, telemetry, mission payloads, platform storage, recovery/deployment hardware and complete vehicle power distribution are **not automatically APAC subsystems**. Their allocation belongs to the future host-platform systems engineering effort. APAC may expose interfaces that a host platform later uses, but no peripheral assignment is assumed without a documented decision.

## 2. Engineering principles

1. Maintain a clear APAC module boundary and separate host-platform boundary.
2. Derive APAC requirements from its controller-module purpose.
3. Keep the design reusable and avoid premature CubeSat/CanSat-specific assumptions.
4. Define measurable requirements and interfaces before implementation.
5. Plan verification before implementation and retain evidence.
6. Review risks and configuration changes continuously.
7. When a host platform is selected, establish a separate system-level allocation and integration process.

## 3. APAC lifecycle and gates

### Phase 0 — Module definition and planning
Define APAC functions, non-functions, stakeholders, intended host contexts, operating environment, constraints and initial risks.
**Exit:** APAC product boundary and initial constraints reviewed.

### Phase 1 — Requirements and Preliminary Design Review (PDR)
Produce the controller-module requirements candidate, internal architecture, connector/interface list, preliminary pin allocation, local power budget, preliminary BOM, verification approach and risk review.
PDR checks: requirements are measurable and uniquely identified; functions are allocated inside/outside APAC; architecture and interfaces are feasible; electrical, mechanical, thermal and environmental concerns are addressed; risks have owners; verification methods and criteria exist.
**Exit:** approval to proceed to detailed design/procurement, with actions recorded.

### Phase 2 — Procurement and detailed design
Maintain an APAC BOM with exact manufacturer part numbers, datasheets, suppliers, cost, quantity and lead time. Review substitutions. Complete APAC schematic, PCB, firmware architecture and ICD.
**Exit:** APAC design/BOM review before fabrication.

### Phase 3 — Manufacturing and assembly
Release reviewed APAC schematic, PCB, fabrication outputs and assembly instructions. Check ERC/DRC, footprints, connector orientation/pin 1, clearances, mounting, sensor exposure and debug access.
**Exit:** APAC manufacturing release approved.

### Phase 4 — APAC subsystem verification
Verify the controller, onboard sensors, local power/reset functions, firmware and each implemented APAC interface independently.
**Exit:** each APAC subsystem has evidence or a documented non-conformance.

### Phase 5 — APAC module integration
Integrate APAC's own hardware and firmware. Verify internal buses, connector interfaces, timing, data formats, fault propagation and resource contention.
**Exit:** APAC module functions meet their acceptance criteria or have approved open actions.

### Phase 6 — CDR preparation
Review APAC requirement closure, design maturity, configuration, verification evidence, BOM, manufacturing package, deviations and residual risks.
**Exit:** APAC CDR readiness package reviewed.

## 4. Future host-platform integration

After deciding between CubeSat and CanSat, create a separate host-platform system definition. That effort should:
- Define mission, operating environment and platform-level requirements.
- Decide which functions APAC owns and which belong to separate subsystems.
- Allocate interfaces for GNSS, telemetry, payload, storage, power and any recovery/deployment functions as appropriate.
- Define platform-level mass, volume, power, data-rate, timing and environmental budgets.
- Create a host-platform ICD and end-to-end verification plan.
- Verify APAC in the actual host configuration.

Do not add host-platform requirements to the APAC register unless they genuinely constrain the controller module.

## 5. Meetings and accountability

During active APAC development, hold a weekly engineering sync as a starting cadence. Cover previous actions, hardware, firmware, requirements/interfaces, procurement, risks/blockers, dependencies and decisions. Publish minutes promptly. Every action has one named owner, due date and completion evidence.

When host-platform work begins, maintain separate platform-level reviews while inviting APAC owners to interface and integration discussions.

## 6. Responsibilities

Assign named owners as the project grows: systems lead; hardware lead; firmware lead; integration/test lead; procurement owner; project owner. One person may hold multiple roles, but ownership must be explicit. Host-platform subsystem owners are assigned separately after platform selection.

## 7. Requirements, interfaces and change control

Requirements must be measurable, unambiguous, feasible and verifiable. For each change, record reason, affected requirements/interfaces/documents/tests, risk and compatibility impact, reviewer/approval and regression tests. The APAC ICD is authoritative for APAC connector and signal definitions. Host-platform interfaces must be managed in the host-platform ICD or a controlled interface annex.

## 8. Verification and validation

Verification asks whether APAC meets its specified controller-module requirements. Validation asks whether APAC is suitable for its intended controller role. Host-platform validation asks whether the integrated CubeSat/CanSat meets its mission needs. These are different claims and require different evidence.

## 9. Configuration and definition of done

Identify APAC hardware revision, firmware commit/tag and test setup. A task is complete when its deliverable is revisioned, requirements linked, documents/interfaces updated, review completed where required, evidence recorded and limitations visible.

## 10. Minimum recurring records

Weekly APAC minutes/action list; APAC BOM/procurement status; risk and interface review; requirements/verification matrix; test reports; PDR/manufacturing-release/CDR records. Maintain separate host-platform records when that project is initiated.
