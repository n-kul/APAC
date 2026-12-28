# APAC Controller-Module Architecture

**Status:** Draft

## 1. Context and system boundary

APAC is a controller module intended to be integrated into a larger host platform. The host platform may eventually be a CubeSat or CanSat; the choice remains open.

The current APAC module comprises an RP2040 Zero carrier-board concept with an onboard BMP280 and MPU6050. GNSS, telemetry, mission payload, platform storage and other vehicle-level functions are not assumed to be inside APAC. They may be separate host subsystems.

## 2. APAC functional blocks

- **Processing:** RP2040 Zero executes controller firmware, acquisition, data handling and local fault monitoring.
- **Pressure sensing:** BMP280 provides pressure and temperature measurements.
- **Inertial sensing:** MPU6050 provides three-axis acceleration and angular-rate measurements.
- **Host interface:** Documented connectors expose selected power, communication and control signals to the host platform. Exact assignments remain TBD.
- **Local power/reset:** APAC's own input, regulation, reset and protection functions are to be defined.
- **Programming/debug:** Supports development, programming and diagnostics.

## 3. Context diagram

```mermaid
flowchart LR
  subgraph HOST["Future host platform: CubeSat or CanSat (TBD)"]
    HOSTPWR[Host power source / distribution]
    GNSS[GNSS subsystem]
    RADIO[Telemetry subsystem]
    PAYLOAD[Mission payload]
    STORE[Platform data storage]
  end
  subgraph APAC["APAC controller module"]
    REG[Local power / reset - TBD]
    MCU[RP2040 Zero]
    BARO[BMP280]
    IMU[MPU6050]
    MCU <--> BARO
    MCU <--> IMU
    REG --> MCU
    REG --> BARO
    REG --> IMU
  end
  HOSTPWR -. "Input interface TBD" .-> REG
  MCU <--> |"Host interface(s) TBD"| GNSS
  MCU <--> |"Host interface(s) TBD"| RADIO
  MCU <--> |"Host interface(s) TBD"| PAYLOAD
  MCU <--> |"Host interface(s) TBD"| STORE
```

The host blocks are contextual examples only. They are not APAC components or confirmed connector assignments.

## 4. Current APAC allocation

| Function | Allocation | State |
|---|---|---|
| Processing | RP2040 Zero | Selected |
| Pressure sensing | BMP280 on carrier PCB | Selected |
| Inertial sensing | MPU6050 on carrier PCB | Selected |
| Host/expansion connectors | Three positions visible in current PCB renders | Functions/pinouts TBD |
| Local power architecture | APAC module input and regulation | TBD |
| Programming/debug | RP2040 Zero-supported method | Confirm exact variant |
| GNSS, radio, payload, platform storage | Host platform or separate subsystems | Outside current APAC baseline |

## 5. Design considerations

- Expose the BMP280 pressure port to the intended ambient pressure; avoid local heating and pressure disturbances.
- Mount the MPU6050 rigidly and document axes relative to APAC's defined coordinate frame and eventual host mounting frame.
- Confirm logic-level compatibility, pull-ups, bus ownership, addresses, interrupt/reset behaviour and bus recovery.
- Define APAC's own input voltage, current, protection, decoupling and return paths.
- Verify connector mating clearance, cable bend radius, retention and pin 1 orientation.
- Confirm exact RP2040 Zero variant and pin map before routing.
- Keep host-specific assumptions out of the APAC design until platform selection and interface allocation.

## 6. Open design closure

Exact controller variant/pinout; sensor bus topology/configuration; connector assignments and mating parts; APAC local power tree/current budget; host-interface data/control requirements; sampling/timestamp/data requirements; mechanical/environmental envelope; and verification limits.
