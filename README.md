# APAC — All-Purpose Avionics Controller

APAC is a modular embedded avionics controller platform based on the Raspberry Pi RP2040 Zero. The current carrier-board concept integrates a BMP280 barometric pressure sensor and an MPU6050 IMU, while reserving connectors for replaceable peripheral modules such as GNSS, telemetry and storage.

> **Status: Early hardware development.** The controller and onboard sensors have been selected. Connector functions/pinouts, exact module part numbers, power architecture, firmware behaviour and verification limits remain under definition. This repository is the engineering record; TBDs are not specifications.

## Current baseline

| Element | Current direction | Status |
|---|---|---|
| Main controller | RP2040 Zero | Selected |
| Barometer | BMP280, onboard | Selected |
| IMU | MPU6050, onboard | Selected |
| External modules | JST-XH vertical PCB headers in current layout | Provisional; pinouts TBD |
| GNSS / radio / storage | External modules | TBD |
| Magnetometer | Optional external module | TBD |
| Power tree and monitoring | To be defined and verified | TBD |
| Recovery-system interface | Separate interface and safety review required | TBD |

The current PCB renders show three external connector positions. Their assignments must be confirmed from the schematic and recorded in the ICD; they must not be inferred from appearance or pin count.

## Objectives

- Modular hardware with replaceable peripheral modules.
- Traceable, measurable system and subsystem requirements.
- Controlled electrical, logical and mechanical interfaces.
- Testable firmware and hardware with recorded evidence.
- Reproducible builds, revisions, procurement and integration.
- Explicit treatment of vibration, power integrity, sensor placement, data integrity and fault handling.

## Repository structure

- `systems/` — systems-engineering lifecycle and review gates.
- `requirements/` — system requirements and traceability.
- `architecture/` — system architecture and functional decomposition.
- `interfaces/` — interface-control document and connector pinouts.
- `verification/` — verification plan, procedures and evidence.
- `engineering/` — risk register and decision log.
- `management/` — meeting minutes and action tracking.
- `procurement/` — BOM and sourcing register.
- `project/` — development roadmap.
- `hardware/` and `firmware/` — design files and source to be added.
- `test-data/` — test logs and datasets.

## Systems-engineering lifecycle

APAC follows a lightweight, evidence-led lifecycle:

1. **Project definition and planning:** mission/use cases, stakeholders, constraints, scope and initial risks.
2. **Requirements and PDR:** measurable requirements, architecture, interfaces, power/mass/size considerations, risks and verification strategy.
3. **Procurement and detailed design:** controlled BOM, datasheet checks, schematic, PCB, firmware architecture and ICD.
4. **Manufacturing:** reviewed fabrication/assembly package and inspection.
5. **Subsystem verification:** independently verify power, controller, sensors, interfaces and firmware.
6. **System integration:** integrate incrementally and verify end-to-end behaviour and fault handling.
7. **CDR preparation:** assess design maturity, requirement closure, evidence, configuration and residual risks.

Regular engineering meetings, minutes, action owners/due dates, procurement tracking, and cross-subsystem requirements/interface/risk reviews are mandatory project habits. See [Systems Engineering Plan](systems/SE_PLAN.md).

## Engineering rules

- Give every requirement a unique ID and a verification method with an objective pass criterion.
- Do not claim verification without recorded evidence and a known hardware/firmware configuration.
- Record significant design choices in the decision log.
- Treat the ICD as the authority for connector pinouts and interface electrical details.
- Record assumptions and TBDs explicitly.
- Assess requirement, interface, risk and test impacts before accepting design changes.
- Keep recovery-related circuitry/interfaces separately reviewed. A bench test does not establish flight readiness.

## Initial next steps

1. Confirm intended missions, operating envelope and system constraints.
2. Confirm exact RP2040 Zero variant and complete pin allocation.
3. Assign functions to every connector and publish pinouts/mating-part numbers.
4. Define power input, regulation, protection and current budget.
5. Review sensor placement, pressure-port exposure, mechanical retention and test access.
6. Define firmware acquisition rates, timestamping, fault handling and data format.
7. Define verification procedures and acceptance limits before declaring features complete.

See [Documentation Index](docs/README.md).
