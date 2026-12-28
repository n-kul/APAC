# APAC Controller-Module Bill of Materials and Procurement Register

**Status:** Initial planning register, not a released purchasing BOM. This BOM covers APAC hardware only, not a future CubeSat/CanSat's GNSS, radio, payload, storage or other platform subsystems.

| Ref/function | Description | Manufacturer part number | Supplier | Qty | Unit cost | Lead time | Status/notes |
|---|---|---|---|---:|---:|---|---|
| U1/controller | RP2040 Zero module | Exact variant TBD | TBD | 1 | TBD | TBD | Confirm footprint and pin map |
| U2/pressure | BMP280 | Exact package/part TBD | TBD | 1 | TBD | TBD | Confirm package and pressure opening |
| U3/IMU | MPU6050 | Exact package/part TBD | TBD | 1 | TBD | TBD | Confirm package and axis orientation |
| J1–J3/host interface | JST-XH vertical PCB headers | Exact pin counts/series part numbers TBD | TBD | TBD | TBD | TBD | Confirm actual connector count, mating housings and pinouts |
| H1–H4/mounting | Mechanical mounting holes | N/A | Fabrication | 4 | TBD | TBD | Confirm finished drill and hardware |
| Passives | Decoupling, pull-ups, resistors, etc. | TBD | TBD | TBD | TBD | TBD | Derive from reviewed APAC schematic |

## Procurement checklist
- [ ] Exact manufacturer part number and datasheet confirmed.
- [ ] Electrical ratings, logic levels and package checked.
- [ ] Footprint checked against manufacturer mechanical drawing.
- [ ] Mating connector/housing/terminals identified.
- [ ] Supplier, availability, price, quantity and lead time recorded.
- [ ] Substitution impact reviewed and approved.
- [ ] Received quantity and condition reconciled.

## Substitution record
| Date | Original | Replacement | Reason | Electrical/mechanical/firmware impact | Approval |
|---|---|---|---|---|---|

Host-platform peripheral BOMs must be maintained in the future host-system repository or a separate controlled section, not mixed into the APAC controller BOM. Marketplace listing titles alone are not sufficient component specifications.
