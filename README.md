# APAC — All-Purpose Avionics Controller

APAC is a **standalone avionics controller module** intended to serve as the processing and onboard-sensing foundation for a larger aerospace platform. It is being developed as a reusable base controller that can later be incorporated into a CubeSat or CanSat. The final host platform has not yet been selected.

**APAC is not the complete flight computer or complete CubeSat/CanSat avionics stack.** Platform-level functions such as GNSS, telemetry, mission-specific payloads, storage, power distribution and recovery interfaces may be implemented in separate modules or elsewhere in the host system. They are not assumed to be built into APAC.

> **Status:** Early hardware development. The current controller concept uses an RP2040 Zero with a BMP280 barometric pressure sensor and MPU6050 IMU on the carrier PCB. Connector functions and pinouts, power architecture, firmware behaviour and verification limits remain under definition.

## Product boundary

**Inside APAC's current scope**
- RP2040 Zero-based processing module.
- Onboard BMP280 pressure/temperature sensing.
- Onboard MPU6050 inertial sensing.
- Carrier PCB, local power and reset requirements, programming/debug access.
- Firmware foundation for controller operation, sensor acquisition, data handling and fault reporting.
- Defined electrical and logical interfaces for integration with a host platform.

**Outside APAC's current scope**
- A complete CubeSat or CanSat design.
- A committed CubeSat-versus-CanSat mission configuration.
- GNSS receiver, telemetry radio, mission payload, deployment/recovery hardware or complete platform storage/power architecture.
- Platform-specific mission logic and interfaces that have not yet been allocated to APAC.

These external functions may connect to APAC in a future host-system design, but their existence does not mean they are APAC subsystems. The host platform will have its own system requirements, architecture and integration/verification plan.

## Current APAC hardware baseline

| Element | Current direction | Status |
|---|---|---|
| Main controller | RP2040 Zero | Selected |
| Barometer | BMP280, onboard | Selected |
| IMU | MPU6050, onboard | Selected |
| Expansion connectors | Vertical JST-XH PCB headers in current layout | Provisional; assignments TBD |
| Local power architecture | To be defined and verified | TBD |
| Programming/debug | RP2040 Zero-supported method | To be confirmed against exact variant |
| Host-platform peripherals | Not part of current APAC baseline | Future system-level allocation |

The current PCB renders show three external connector positions. Their intended functions and pin assignments must be confirmed from the schematic and recorded in the ICD. Do not infer that they are GNSS, radio or storage connectors.

## Engineering objectives

- Create a reusable controller module that can support more than one host-platform concept.
- Keep the APAC product boundary distinct from the eventual CubeSat/CanSat system boundary.
- Maintain traceable, measurable requirements and controlled interfaces.
- Make hardware and firmware testable with recorded evidence.
- Account for vibration, power integrity, sensor placement, data integrity and fault handling at the controller-module level.
- Avoid prematurely locking the design to one mission or host platform.

## Repository structure

- `systems/` — systems-engineering lifecycle and review gates.
- `requirements/` — APAC controller-module requirements and traceability.
- `architecture/` — APAC internal architecture and functional decomposition.
- `interfaces/` — APAC electrical/logical/mechanical interfaces.
- `verification/` — controller-module verification procedures and evidence.
- `engineering/` — risk register and decision log.
- `management/` — meeting minutes and action tracking.
- `procurement/` — APAC BOM and sourcing register.
- `project/` — APAC development roadmap.
- `hardware/` and `firmware/` — design files and source to be added.
- `test-data/` — test logs and datasets.

## Systems-engineering lifecycle

APAC follows a lightweight, evidence-led lifecycle: project definition; requirements and PDR; detailed design and procurement; manufacturing; subsystem verification; controller-module integration; and CDR preparation.

The CubeSat/CanSat platform selection will be treated as a separate system-level decision. Once selected, a host-platform project can define its mission, allocate functions to APAC and other subsystems, and verify the integrated vehicle. See [Systems Engineering Plan](systems/SE_PLAN.md).

## Engineering rules

- Give every APAC requirement a unique ID, verification method and objective pass criterion.
- Do not assign host-platform functions to APAC without an explicit allocation decision.
- Treat the ICD as the authority for APAC connector pinouts and electrical details.
- Do not claim verification without recorded evidence and a known hardware/firmware configuration.
- Record assumptions and TBDs explicitly.
- Assess requirement, interface, risk and test impacts before accepting design changes.
- A successful controller bench test does not establish host-platform or flight readiness.

## Initial next steps

1. Confirm APAC's controller-module functions and non-functions.
2. Confirm exact RP2040 Zero variant and complete pin allocation.
3. Assign and document the actual purpose of each connector from the schematic.
4. Define APAC's local power input, regulation, protection and current budget.
5. Review sensor placement, pressure-port exposure, mechanical retention and test access.
6. Define controller firmware acquisition, timestamping, fault handling and data interfaces.
7. Define controller-level verification procedures and acceptance limits.
8. Keep CubeSat/CanSat host-platform requirements separate until the platform decision is made.

See [Documentation Index](docs/README.md).
