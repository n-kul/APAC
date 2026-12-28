# APAC Interface Control Document (ICD)

**Status:** Draft. Connector pinouts are intentionally unassigned until confirmed against the schematic.

## Purpose
This is the authoritative record for electrical, logical and mechanical interfaces between the APAC carrier PCB, RP2040 Zero and external modules.

## Interface register
| ID | Endpoint | Planned interface | State |
|---|---|---|---|
| IF-001 | RP2040 Zero to BMP280 | Onboard connection; bus TBD | Confirm from schematic |
| IF-002 | RP2040 Zero to MPU6050 | Onboard connection; bus TBD | Confirm from schematic |
| IF-003 | External GNSS | JST-XH connector; pinout TBD | Open |
| IF-004 | External radio | JST-XH connector; pinout TBD | Open |
| IF-005 | External storage | JST-XH connector; pinout TBD | Open |
| IF-006 | Programming/debug | RP2040 Zero USB/debug pins as applicable | Confirm exact variant |
| IF-007 | Input power | Connector and pinout TBD | Open |

Current PCB renders show three external connector positions. Their assignments must be confirmed from the schematic, not inferred from appearance or pin count.

## Connector definition template
### J___ / IF-___
- Function/module:
- PCB connector manufacturer, series and exact part number:
- Mating housing and terminal part numbers:
- Pitch / pin count / orientation:
- Pin 1 marking and orientation:
- Voltage domain / current budget:
- Signal protocol, direction and timing:
- Cable/wire specification and mechanical retention:

| Pin | Signal | Direction from APAC view | Voltage/domain | Notes |
|---:|---|---|---|---|
| 1 | TBD | TBD | TBD | |
| 2 | TBD | TBD | TBD | |
| 3 | TBD | TBD | TBD | |
| 4 | TBD | TBD | TBD | |
| 5 | TBD | TBD | TBD | |

Adjust the table to actual connector pin count.

## Electrical/interface rules
Record direction, voltage, current, power/ground/signal classification, logic limits and bus settings. Document I2C pull-ups/address, SPI mode/frequency, UART baud/levels and interrupt/reset behaviour. Verify connector pin numbering against manufacturer drawings and the actual footprint. Identify unused pins explicitly.

## Change control
Any connector, pinout, voltage, bus or mating-part change requires an ICD update, schematic/PCB review, firmware impact assessment, connected-module compatibility check and verification update. Record significant decisions in the decision log.