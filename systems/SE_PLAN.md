# APAC Systems Engineering Plan

**Status:** Draft. This is the project process baseline proposal, not a claim that reviews have already occurred.

## Purpose and principles
Develop APAC as a complete system rather than a collection of modules. Begin with mission needs; derive measurable requirements; define interfaces early; manage risks; plan verification before implementation; verify subsystems before integration; and retain configuration and test evidence.

## Lifecycle and review gates

### 0. Project definition and planning
Define stakeholders, mission/use cases, operating scenarios, intended functions, exclusions, constraints, work breakdown and initial risks.
**Exit:** scope and initial constraints reviewed.

### 1. Requirements and Preliminary Design Review (PDR)
Produce a requirements baseline candidate, architecture, interface list, preliminary pin allocation, power budget, preliminary BOM, verification approach and risk review.
PDR checks: requirements are measurable and uniquely identified; functions are allocated; architecture and interfaces are feasible; power, mechanical, thermal, environmental and EMC considerations are addressed; risks have owners; verification methods and criteria exist; open assumptions are visible.
**Exit:** approval to proceed to detailed design/procurement, with actions recorded.

### 2. Procurement and detailed design
Maintain a controlled BOM with manufacturer part numbers, datasheets, supplier, cost, quantity, lead time and order status. Review substitutions for electrical, mechanical and firmware impact. Complete schematic, PCB, firmware architecture and ICD.
**Exit:** design/BOM review before fabrication and significant purchasing commitments.

### 3. Manufacturing and assembly
Release reviewed schematic, PCB, fabrication outputs and assembly instructions. Check ERC/DRC, footprints against datasheets, connector orientation/pin 1, drill sizes, clearances, board outline, mounting, sensor exposure and debug access.
**Exit:** manufacturing release approved.

### 4. Subsystem verification
Independently verify power, RP2040 boot/programming, BMP280, MPU6050, external interfaces, storage/telemetry when selected, and firmware fault handling.
**Exit:** each subsystem has evidence or a documented non-conformance.

### 5. System integration
Integrate incrementally. Verify interfaces, voltage levels, bus ownership, timing, data formats, fault propagation and resource contention.
**Exit:** end-to-end functions meet acceptance criteria or have approved open actions.

### 6. CDR preparation
Review requirement closure, design maturity, configuration, verification evidence, BOM, manufacturing package, deviations and residual risks.
**Exit:** CDR readiness package reviewed. CDR or bench success alone does not authorise flight.

## Meetings and accountability
During active development, hold a weekly engineering sync as a starting cadence. Each meeting covers previous actions, subsystem updates, requirements/interfaces, procurement/BOM, risks/blockers, dependencies and decisions. Publish minutes promptly. Every action has one named owner, due date and completion evidence. Review cross-subsystem dependencies, interfaces and risks, not just departmental progress.

## Responsibilities
Assign named owners as the project grows: systems lead (requirements/architecture/interfaces/risks); hardware lead (schematic/PCB/power); firmware lead (drivers/scheduling/data/fault handling); integration and test lead (procedures/evidence); procurement owner (BOM/sourcing/inventory); project owner (scope/schedule/resources/reviews). One person may hold multiple roles, but ownership must be explicit.

## Requirements and change control
Requirements use unique IDs and shall be measurable, unambiguous, feasible and verifiable. For each change, describe the reason, affected requirements/interfaces/documents/tests, risk and compatibility impact, reviewer/approval, and required regression tests. Update related records together. The ICD is authoritative for connector and signal definitions.

## Verification and validation
Verification asks whether implementation meets specified requirements. Validation asks whether the system meets the intended mission/user need in context. Use inspection, analysis, demonstration or test. A serial printout or successful compile is not sufficient evidence for every performance claim.

## Configuration and definition of done
Identify hardware revision, firmware commit/tag and test setup. A task is complete when its deliverable is present and revisioned, relevant requirements are linked, documents/interfaces are updated, required review is complete, verification evidence is recorded, and limitations/actions are visible.

## Minimum recurring records
Weekly minutes and action list; current BOM/procurement status; risk and interface review; requirements/verification matrix; test reports; PDR/manufacturing-release/CDR review records.