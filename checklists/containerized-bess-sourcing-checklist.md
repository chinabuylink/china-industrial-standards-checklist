# Containerized BESS Sourcing Checklist

Use this checklist when comparing containerized battery energy storage systems from Chinese manufacturers. Compare usable energy, the configuration named on each safety document, and the AC or DC scope. Do not compare nameplate energy alone, and do not accept a standard name without checking which model the report covers.

Full guide: [Containerized BESS Sourcing Guide: Evaluating Chinese Energy Storage Manufacturers](https://chinabuylink.com/guides/containerized-bess-battery-storage-sourcing-guide/).

## 1. System definition

A containerized BESS combines LFP cells, racks, a battery management system (BMS), thermal management, fire protection and, in AC-coupled designs, a power conversion system (PCS). An energy management system (EMS) may be in the container scope or on the site side. Write the boundary into the RFQ.

| RFQ field | Buyer entry |
| --- | --- |
| Application | Peak shaving, backup, microgrid, renewable shifting, other |
| Required power and duration | kW or MW, and hours |
| Usable energy at beginning of life | kWh or MWh, with depth of discharge and temperature |
| Usable energy at end of warranty | kWh or MWh, with retention definition |
| Daily cycles and expected annual throughput | |
| Coupling | AC-coupled or DC-coupled |
| Grid voltage, frequency and grid code | |
| Scope of PCS, transformer, MV switchgear and EMS | Included / excluded / optional |
| Site temperature, altitude, humidity, corrosion class | |
| Destination standards and listings | Name the quoted model on each document |
| Quantity, delivery, spare parts, FAT scope | |

## 2. Cells and usable energy

"Grade A" is a commercial classification, not an IEC or UL term. It generally means new cells from the stated manufacturer that meet that manufacturer's specification for capacity, internal resistance and self-discharge. Ask for evidence instead of the label.

| Check | Record |
| --- | --- |
| Cell manufacturer and cell model | |
| Nominal capacity, for example 314 Ah | |
| Date codes and batch consistency | |
| Incoming inspection and matching method | |
| Traceability from cell to rack and container | |
| Whether cell substitution is allowed | |
| Installed energy versus usable energy | |
| Depth of discharge, temperature and end-of-life capacity behind any cycle-life figure | |
| Warranty curve, including retention by year | |

### Published example

The ChinaBuyLink BESS guide uses published data from Sichuan Aviation Electrical Micro Energy Co., Ltd. (AEME) as a worked example. AEME lists LFP 314 Ah cells for its MassPower container models.

| Item | ESS-AC-1000/2170-L | ESS-DC-5015-L |
| --- | --- | --- |
| Cell | LFP 314 Ah | LFP 314 Ah |
| Energy / configuration | 2170 kWh (9P240S) | 5.015 MWh (12P416S) |
| Rated DC voltage (range) | 768 V (672–864 V) | 1331.2 V (1165–1498 V) |
| Charge/discharge rate | 0.5P | 0.5P |
| Cycle performance | ≥ 8000 cycles | ≥ 8000 cycles |
| Cooling | Liquid + forced air | Liquid + forced air |
| Fire suppression | Aerosol + water spray | Aerosol + water spray |
| Dimensions (W × D × H) | 6,058 × 2,438 × 2,591 mm | 6,058 × 2,438 × 2,896 mm |
| Weight | Below 28 t | Below 41.8 t |
| Protection / corrosion | IP55; C4 (C5 optional) | IP55; C4 (C5 optional) |

9P240S means 240 cells in series and 9 in parallel. 12P416S means 416 in series and 12 in parallel. At 0.5P, a full discharge takes about two hours, so the 2170 kWh model corresponds to roughly 1 MW on the DC side. Confirm whether quoted power is DC or at the AC terminals after PCS losses.

The figure of ≥ 8000 cycles is listed without test temperature, depth of discharge or end-of-life capacity retention. Maximum depth of discharge is listed as 100% at 25 ± 2°C. Ask for the cycle-test conditions and the warranty curve.

The model name ESS-AC-1000/2170-L should not be read on its own as proof that a PCS is integrated. Confirm the AC equipment in the quoted scope.

AEME is listed on ChinaBuyLink as a featured partner for battery energy storage. Featured partner is a commercial profile status, not proof of identity, factory or product verification.

## 3. Standards and transport documents

| Document | What it covers | What to check |
| --- | --- | --- |
| UL 9540 | Safety of energy storage systems and equipment | Listed system configuration, not a cell-only report |
| UL 9540A | Test method for thermal runaway fire propagation in battery energy storage systems | Test level (cell, module, unit, installation), tested configuration, laboratory. It is not a pass certificate covering every installation |
| IEC 62619 | Safety of secondary lithium cells and batteries for industrial applications | Model, laboratory, report date |
| IEC 63056 | Safety of secondary lithium batteries for electrical energy storage systems | Quoted battery system covered |
| IEC 62933-5-2 | Safety of grid-integrated electrochemical storage systems | System-level scope |
| IEC 62477-1 | Safety of power electronic converter systems | PCS model covered |
| UN 38.3 | Transport tests for lithium cells and batteries | Test summary for the shipped cells or batteries |
| UN 3536 | Lithium batteries installed in cargo transport units | Dangerous-goods shipping documents |
| NFPA 855 | Installation of stationary energy storage systems in the US | Site separation and fire protection, applied by the project, not a factory product certificate |

UL 9540A is not the same as UL 9540. Ask which UL 9540A level was tested, on which configuration, and whether the results support the project spacing.

A standard name in a brochure is not evidence that the delivered configuration was tested. If a DC model is quoted, ask for its corresponding fire-propagation and system safety documents even when an AC model in the same family lists them.

## 4. Thermal management and fire protection

LFP cells can still enter thermal runaway through internal short circuit, overcharge, mechanical damage or external heating. The container-level question is whether one failing cell propagates to neighbouring modules, and how released gases are detected and vented.

| Item | Ask |
| --- | --- |
| Cooling method | Liquid, air, or both |
| Auxiliary consumption | Power used by cooling and controls, and whether it is excluded from usable energy |
| Derating | Temperature and altitude limits, and the derating curve |
| Detection | Combustible-gas, smoke, heat |
| Suppression | Agent, trigger, coverage |
| Ventilation | How flammable gas is vented |
| External water connection | Whether a fire-brigade connection is provided |
| Propagation evidence | UL 9540A level and configuration |

Published AEME limits to treat as questions, not as universal values: operating temperature from −25°C to 55°C with derating above 45°C; humidity 0–95% RH non-condensing. Altitude is 3000 m in one specification table, while feature text refers to operation up to 5,000 m. Ask which limit applies to the quoted configuration. IP55 and corrosion class C4 (C5 optional) matter for coastal or industrial sites.

## 5. BMS, PCS and EMS integration

| Layer | Role | RFQ requirement |
| --- | --- | --- |
| BMS | Monitors cell voltage and temperature, balances cells, disconnects the battery on fault | Architecture, protection thresholds, alarm handling, configuration control |
| PCS | Converts between DC battery power and AC grid power | Included or not; rated AC power; topology if relevant; grid code; model on IEC 62477-1 if claimed |
| EMS | Dispatches operating modes and coordinates site assets | Included or not; modes such as peak shaving, backup or microgrid; protocol ownership |
| Communications | Data exchange with PCS, EMS and site SCADA | Protocols such as Modbus TCP or CAN, point list, cybersecurity expectations if any |

State AC or DC coupling. The coupling method determines whether the PCS, transformer and MV switchgear are part of the container scope, and it changes the voltage interface and site design.

## 6. Site and transport

- Check container weight against road permits, crane capacity and foundation.
- Confirm whether the container ships with batteries installed.
- Confirm which dangerous-goods documents apply, including the UN 38.3 test summary and UN 3536 where relevant.
- Confirm corrosion class, IP rating, and cable entry.
- Confirm noise and auxiliary power supply for cooling.

## 7. Factory acceptance test (FAT) checklist

Agree the FAT scope before production. Witness or review records for the quoted serial numbers.

| FAT item | Acceptance basis | Result |
| --- | --- | --- |
| Nameplate and configuration | Model, energy, voltage and serial numbers match the contract | |
| Cell traceability | Cell manufacturer, model, date codes and rack mapping available | |
| Incoming inspection records | Capacity, internal resistance and visual checks recorded | |
| Insulation resistance | Contract or applicable standard limit, test voltage recorded | |
| BMS configuration | Protection thresholds match the approved settings; alarms and trip demonstrated | |
| Communication | BMS to PCS/EMS protocol and point list demonstrated | |
| Cooling | Leak test of liquid circuit if fitted; fans or pumps run; alarms demonstrated | |
| Fire detection and suppression interface | Detection signals and suppression release logic demonstrated, without an unsafe discharge unless agreed | |
| Capacity or energy test | Charge/discharge at agreed power, temperature and duration; usable energy recorded | |
| Auxiliary consumption | Recorded if it affects guaranteed usable energy | |
| Earthing and polarity | Checked | |
| Documents pack | IEC 62619, UN 38.3 test summary, and destination listings that name the quoted model | |
| Punch list | Open items classified, with owners and dates | |

For a factory review, add cell incoming inspection, module connection process, BMS configuration control, insulation testing, cooling leak tests and the end-of-line capacity test. See the [factory audit checklist](https://chinabuylink.com/guides/factory-audit-checklist-for-overseas-buyers/).

## 8. Document request list

- [ ] Cell manufacturer, model, datasheet and grade definition
- [ ] Usable energy at beginning of life and end of warranty, with DoD and temperature
- [ ] Cycle-life test conditions
- [ ] UL 9540 listing, if required, naming the system configuration
- [ ] UL 9540A report, with test level and configuration
- [ ] IEC 62619 and IEC 63056 reports for the quoted battery
- [ ] UN 38.3 test summary
- [ ] PCS documents, including IEC 62477-1 if claimed
- [ ] Single-line diagram and scope split for PCS, transformer, MV switchgear and EMS
- [ ] Communication protocol list
- [ ] Thermal and fire-protection description
- [ ] FAT procedure

Send the RFQ through [ChinaBuyLink](https://chinabuylink.com/submit-rfq/). Read supplier status with the [verification methodology](https://chinabuylink.com/verification-methodology/). Standards interpretation: [How to Read ISO, CE, ASTM and IEC References](https://chinabuylink.com/guides/how-to-read-iso-ce-astm-iec-references-on-supplier-documents/). Guide index: [chinabuylink.com/guides](https://chinabuylink.com/guides/).
