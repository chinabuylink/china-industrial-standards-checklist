# Industrial Dehumidifier RFQ Spec Sheet

Use this sheet to request comparable quotations for industrial and commercial dehumidifiers from Chinese manufacturers. Capacity is meaningless without the inlet condition. Compare litres per day only when temperature and relative humidity are the same.

Full selection guide: [Industrial & Commercial Dehumidifier Selection Guide: Sourcing from China](https://chinabuylink.com/guides/industrial-dehumidifier-selection-guide-china/).

## 1. State the duty before naming a model

| RFQ field | Buyer entry | Why it is required |
| --- | --- | --- |
| Application | Restoration / warehouse / pool hall / cold store / process drying / other | Chooses refrigerant, LGR or desiccant rotor |
| Installation | Portable, wall-mounted, ceiling-mounted, ducted | Changes airflow, static pressure and drainage |
| Room volume | m³ | Input to moisture load |
| Design inlet condition | °C and % RH | Capacity must be quoted at this condition |
| Lowest operating temperature | °C | Refrigerant units lose capacity and defrost more often as air gets colder |
| Target condition | % RH and dew point | RH alone depends on temperature |
| Moisture sources | Ventilation, infiltration, occupants, wet process, water surface, wet materials | Sets litres per day to remove |
| Operating hours | h/day | Converts a daily load into required capacity |
| Quantity and delivery | | Commercial basis |
| Destination voltage and frequency | V / Hz, plug | Electrical version must match the market |

## 2. Capacity: same condition, stated unit

North American portable capacity is commonly rated under AHAM at 26.7°C (80°F) and 60% RH, in pints per day. Datasheets aimed at other markets often quote L/day or kg/h at 30°C/80% RH, or at another condition. 26.7°C/60% RH is sometimes rounded to 27°C/60% RH in commercial summaries. Ask for the exact test temperature, not the rounded label.

Conversions:

- 1 US pint = 0.473 litre. Multiply US pints per day by 0.473 to get litres per day.
- kg/h × 24 = L/day, treating condensate density as approximately 1 kg/L.
- 100 PPD is about 47.3 L/day.

Do not compare a 30°C/80% RH figure with a 26.7°C/60% RH figure. Capacity rises as inlet air becomes warmer and wetter, and falls in cold or dry air.

### Published example, not a universal rating

The ChinaBuyLink dehumidifier guide uses published data from Zhejiang Preair Electrical Appliance Industry Co., Ltd. as a worked example. The LGR85 is listed at 85 PPD (about 40 L/day) at 26.7°C/60% RH, 145 PPD (about 69 L/day) at 30°C/80% RH, 165 PPD (about 78 L/day) at 32°C/90% RH, and 16 PPD (about 7.6 L/day) at 40°C/20% RH.

| Model | 26.7°C/60% RH | Approx. L/day at 26.7°C/60% RH | 30°C/80% RH | Airflow | Power | Supply |
| --- | --- | --- | --- | --- | --- | --- |
| LGR85 | 85 PPD | 40 | 145 PPD | 190 CFM | 655 W | 115 V / 60 Hz |
| LGR105 | 105 PPD | 50 | 165 PPD | 210 CFM | 875 W | 115 V / 60 Hz |
| LGR125 | 125 PPD | 59 | 200 PPD | 300 CFM | 1015 W | 115 V / 60 Hz |
| LGR155 | 155 PPD | 73 | 240 PPD | 300 CFM | 1070 W | 115 V / 60 Hz |
| VT70E | 70 PPD | 33 | Not listed | 230 CFM | 540 W | 115 V / 60 Hz |
| PRO210S | 210 PPD | 99 | 330 PPD | 550 CFM | 1320 W | 230 V / 60 Hz |

The PRO210S is also listed at 110 PPD at 14°C/60% RH, about half its warm-condition rating. Ask for the capacity curve, or for capacity at the site design temperature and humidity.

These rows illustrate why the rating condition must travel with the number. They are not a recommendation of a supplier. On ChinaBuyLink, a featured-partner label is a commercial profile status, not proof of identity, factory or product verification.

## 3. Technology comparison

| Selection factor | Refrigerant / LGR | Desiccant rotor |
| --- | --- | --- |
| Method | Condensation on a coil below the dew point | Adsorption on a wheel, with heat regeneration |
| Typical fit | Restoration, basements, warehouses, pools, grow rooms at moderate temperature | Cold stores, unheated spaces, low dew-point process air |
| Low temperature | Capacity drops and defrost cycles increase | Continues to adsorb moisture |
| Energy input | Compressor and fans | Fans plus regeneration heater |
| Air streams | One process stream; condensate drain | Process air plus regeneration exhaust, which must be ducted outside |

State the required technology in the RFQ. A refrigerant catalogue does not imply that a desiccant rotor is available.

## 4. Parameters to require on every quotation

| Parameter | What to specify | Supplier response |
| --- | --- | --- |
| Capacity at design condition | L/day at stated °C and % RH | |
| Capacity at 26.7°C/60% RH | L/day or PPD, for comparison | |
| Capacity at 30°C/80% RH | L/day or PPD, for comparison | |
| Rating basis | AHAM, manufacturer test, or other; attach curve if capacity is an acceptance point | |
| Refrigerant | Type and charge. R32 is an A2L refrigerant with lower flammability; ask for charge and safety instructions | |
| Airflow | CFM or m³/h | |
| External static pressure | Required if ducted | |
| Operating temperature range | °C, and defrost method | |
| Operating humidity range | % RH | |
| Power input | W or kW at the rating condition | |
| Power supply | Voltage, frequency, phase, plug | |
| IP rating | IEC 60529 code for the quoted model, especially wash-down, outdoor or pool-hall use | |
| Drainage | Gravity drain or condensate pump, lift, port thread | |
| Duct connection | Duct size or adapter | |
| Filtration | Filter grade and access | |
| Housing | Corrosion protection for pools or coastal sites | |
| Controls | Humidistat, remote monitoring, BMS protocol such as Modbus | |
| Noise | dB(A) and measurement distance | |
| Dimensions and weight | | |
| Coil protection | Coating, if chloramine or corrosive air is present | |

## 5. Documents

| Document | What it covers | Check |
| --- | --- | --- |
| Capacity test data | Moisture removal at a stated condition | Condition, model, and whether the figure is an acceptance value |
| ISO 9001 | Factory quality management system | Certificate number, scope, site, validity. Not a capacity rating |
| CE Declaration of Conformity | Applicable EU legislation, often Low Voltage Directive 2014/35/EU, EMC Directive 2014/30/EU and RoHS Directive 2011/65/EU | Model and voltage match the quotation |
| Safety test report | Often IEC 60335-2-40 with IEC 60335-1 for electrical heat pumps, air conditioners and dehumidifiers | Model, edition, voltage |
| UL or CSA, if the destination requires it | North American product safety, often UL 60335-2-40 or the applicable CSA standard | Listed model and electrical rating |
| IP test or declaration | Enclosure protection under IEC 60529 | Quoted model |

ISO 9001, CE and UL do not establish moisture-removal capacity.

## 6. Installation details that change the quotation

Published examples from the same guide, useful as prompts rather than as requirements for every project:

| Item | What to confirm | Published example |
| --- | --- | --- |
| Drainage | Gravity drain or condensate pump | LGR85 and LGR155: pump with 6 m pipe. VT70E: gravity drain. PRO210S: 3/4 inch NPT port |
| Duct connection | Duct size, adapter, external static pressure | LGR85: 8 inch. LGR155: 12 inch. VT70E: flange adapter |
| Filtration | Filter grade | LGR models: SUS304. PRO210S: MERV 8 |
| Housing | Corrosion resistance | LGR models: roto-moulded polyethylene. PRO210S: sheet metal |
| Controls | Humidistat, monitoring, protocol | LGR155: app, Wi-Fi, timer. PRO210S: Modbus |
| Refrigerant | Type | R32 on the listed LGR and PRO210S models |

## 7. Buyer checklist before sending the RFQ

- [ ] Application and installation type
- [ ] Design inlet temperature and RH, and lowest operating temperature
- [ ] Target RH or dew point, and hours per day
- [ ] Moisture sources and calculated load in L/day at the design condition
- [ ] Required capacity at the design condition, plus capacity at 26.7°C/60% RH and at 30°C/80% RH
- [ ] Refrigerant or desiccant requirement
- [ ] Airflow and external static pressure if ducted
- [ ] Voltage, frequency, plug and destination electrical documents
- [ ] IP rating, drainage, duct size, controls, corrosion protection, noise and refrigerant
- [ ] Quantity, OEM/ODM requirements, spare parts, warranty and delivery date

Send the completed sheet with the [multi-product RFQ](https://chinabuylink.com/submit-rfq/). Supplier status should be read with the [verification methodology](https://chinabuylink.com/verification-methodology/). More engineering guides: [chinabuylink.com/guides](https://chinabuylink.com/guides/).
