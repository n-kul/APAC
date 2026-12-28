# APAC Interface Control Document (ICD)

**Status:** Draft. This ICD controls interfaces on the APAC controller module. It does not define the complete CubeSat/CanSat platform interfaces.

## 1. Purpose and boundary

Record electrical, logical and mechanical interfaces between the APAC carrier PCB, RP2040 Zero, onboard sensors and any host-platform/approved expansion connection.

GNSS, telemetry, payload and platform storage are not assigned to APAC connectors unless the schematic and a reviewed interface decision explicitly allocate them.

## 2. APAC interface register

| ID | Endpoint | Planned interface | State |
|---|---|---|---|
| IF-001 | RP2040 Zero to BMP280 | Onboard connection; bus TBD | Confirm from schematic |
| IF-002 | RP2040 Zero to MPU6050 | Onboard connection; bus TBD | Confirm from schematic |
| IF-003 | APAC host/expansion connector 1 | JST-XH vertical header; function/pinout TBD | Open |
| IF-004 | APAC host/expansion connector 2 | JST-XH vertical header; function/pinout TBD | Open |
| IF-005 | APAC host/expansion connector 3 | JST-XH vertical header; function/pinout TBD | Open |
| IF-006 | Programming/debug | RP2040 Zero USB/debug pins as applicable | Confirm exact variant |
| IF-007 | APAC module input power | Connector and pinout TBD | Open |

Current PCB renders show three external connector positions. Their assignments must be derived from the schematic and approved APAC requirements, not guessed from the connector count or from a presumed GNSS/radio/storage architecture.

## 3. Connector definition template

### J___ / IF-___
- Function and boundary (APAC input, APAC output, host data, control, etc.):
- PCB connector manufacturer, series and exact part number:
- Mating housing and terminal part numbers:
- Pitch / pin count / orientation:
- Pin 1 marking and orientation:
- Voltage domain / current budget:
- Signal protocol, direction and timing:
- Cable/wire specification and mechanical retention:
- Host-side assumptions and constraints:

| Pin | Signal | Direction from APAC view | Voltage/domain | Notes |
|---:|---|---|---|---|
| 1 | TBD | TBD | TBD | |
| 2 | TBD | TBD | TBD | |
| 3 | TBD | TBD | TBD | |
| 4 | TBD | TBD | TBD | |
| 5 | TBD | TBD | TBD | |

Adjust to actual connector pin count.

## 4. Electrical/interface rules

Record direction, voltage, current, power/ground/signal classification, logic limits and bus settings. Document I2C pull-ups/address, SPI mode/frequency, UART baud/levels and interrupt/reset behaviour. Verify connector pin numbering against manufacturer drawings and the actual footprint. Identify unused pins explicitly. Define power sequencing and fault behaviour where relevant.

## 5. Host-platform interface allocation

When a CubeSat or CanSat host is selected, create a host interface allocation that maps each host subsystem to APAC signals without silently expanding APAC's product scope. The host design must verify compatibility, timing, electrical limits and end-to-end data behaviour.

## 6. Change control

Any connector, pinout, voltage, bus or mating-part change requires an ICD update, schematic/PCB review, firmware impact assessment, connected-host compatibility check and verification update. Record significant decisions in the decision log.
