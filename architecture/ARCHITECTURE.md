# APAC Preliminary System Architecture

**Status:** Draft

## Context
The current concept is an RP2040 Zero mounted on a carrier PCB. The carrier integrates a BMP280 and MPU6050. External peripherals such as GNSS, radio and storage are intended to be replaceable modules connected through board-mounted connectors.

## Functional blocks
- **Processing:** RP2040 Zero runs acquisition, data handling, fault monitoring and application logic.
- **Pressure sensing:** BMP280 provides pressure and temperature measurements.
- **Inertial sensing:** MPU6050 provides three-axis acceleration and angular-rate measurements.
- **Expansion:** External modules provide GNSS, telemetry, storage or optional sensing once selected.
- **Power/supervision:** Input, regulation, protection, monitoring and reset architecture remain to be defined.
- **Mechanical integration:** Mounting, connector access, module retention and sensor exposure support installation.

## Preliminary block diagram
```mermaid
flowchart TB
 PWR[Input power and protection - TBD] --> REG[Regulation - TBD]
 REG --> MCU[RP2040 Zero]
 REG --> BARO[BMP280]
 REG --> IMU[MPU6050]
 MCU <-->|Bus TBD| BARO
 MCU <-->|Bus TBD| IMU
 MCU <-->|Interface TBD| GNSS[External GNSS]
 MCU <-->|Interface TBD| RF[External telemetry]
 MCU <-->|Interface TBD| STORE[External storage]
 MCU --> DBG[Programming and debug]
```

## Current allocation
| Function | Allocation | State |
|---|---|---|
| Processing | RP2040 Zero | Selected |
| Pressure | BMP280 on carrier PCB | Selected |
| Inertial | MPU6050 on carrier PCB | Selected |
| GNSS | External module | TBD |
| Radio | External module | TBD |
| Storage | External module | TBD |
| Magnetometer | Optional external module | TBD |
| Buzzer | Not included in current PCB direction | Omitted |
| Battery monitoring | Candidate function | TBD |
| Watchdog | Candidate function | TBD |

## Design considerations
- Expose the BMP280 pressure port to ambient pressure through the intended enclosure; avoid local heating and pressure disturbances.
- Mount the MPU6050 rigidly and document axes relative to the vehicle coordinate frame.
- Confirm logic-level compatibility, pull-ups, bus ownership, addresses, interrupt/reset behaviour and bus recovery.
- Define peak and steady-state power budgets, protection, decoupling and return paths.
- Verify connector mating clearance, cable bend radius, retention and pin 1 orientation.
- Confirm exact RP2040 Zero variant and pin map before routing.

## Open design closure
Exact controller variant/pinout; sensor bus topology and configuration; connector assignments and mating parts; power tree and current budget; peripheral module selection; sampling/timestamp/data requirements; mechanical/environmental envelope; and verification limits.