# Solar, Hybrid ESS & Solar Water Pump Inverter Open Engineering Specs (CSV)

Structured, machine-readable CSV datasets covering **13 B2B OEM/ODM inverter & energy storage architectures** plus a **global regional grid-voltage & compliance reference table** for solar distributors, EPC contractors, and off-grid integrators.

Maintained by **[InverterCraft](https://invertercraft.com)**.

## Included Open CSV Datasets

| File | Coverage | Key Engineering Fields |
|---|---|---|
| [`datasets/inverter-ess-specifications.csv`](datasets/inverter-ess-specifications.csv) | 13 Models (`IC-OFF-5.5K`, `IC-OFF-10.2K`, `IC-HYB-12K-SP`, `IC-HYB-12K-3P`, `IC-HYB-50K-CI`, `IC-PUMP-7.5K`, `IC-MIC-2000Q`, RV pure sine wave) | Rated power, DC/battery input, AC output grid architecture, PV MPPT range, IP rating, target compliance standards |
| [`datasets/global-grid-voltage-reference.csv`](datasets/global-grid-voltage-reference.csv) | 6 Global Regional Grid Profiles (North America / Caribbean, EU / UK / AU, GCC / South Africa, Africa Off-Grid, LATAM, Irrigation VFD) | Grid architecture, nominal voltage/frequency, regional compliance frameworks, matched inverter class |

## Engineering Selection Guides

- **All Engineering Guides**: https://invertercraft.com/guides/
- [Split-Phase 120/240V vs Single-Phase 230V Hybrid Inverters](https://invertercraft.com/guides/split-phase-vs-single-phase-hybrid-inverter/)
- [Pairing 5.5–10.2 kW Off-Grid Inverters with LiFePO4 Batteries (CAN/RS485 BMS Guide)](https://invertercraft.com/guides/off-grid-inverter-lifepo4-bms-pairing/)
- [Battery-Free Solar Water Pump Inverters (VFD 2.2–37 kW) Sizing & MPPT Guide](https://invertercraft.com/guides/solar-water-pump-inverter-vfd-sizing/)

## Compliance & Third-Party Notice

Target compliance standards (such as UL 1741, IEEE 1547, VDE-AR-N 4105, EN 50549, IEC 62109) are listed for regional engineering orientation; project-specific certification dossiers and test reports should always be confirmed with local utilities and authorities prior to installation. Third-party battery/BMS brands referenced in guides are independent entities.

## Technical Contact & License

- Website: https://invertercraft.com
- Engineering RFQ Desk: `sales@invertercraft.com` | WhatsApp: `+86 130 4930 1888`
- Dataset License: [CC BY 4.0](LICENSE)


## Latest Interactive Tools & Reference Guides (v1.1.0)

- **Live HTML Reference Portal**: https://forestgolden.github.io/solar-hybrid-inverter-spec-tables/
- **Open Solar Inverter, LiFePO4 Battery & Container Sizing Calculator**: https://invertercraft.com/sizing-calculator/
- [Interactive Solar Inverter, LiFePO4 Backup & Container Sizing Calculator](https://invertercraft.com/sizing-calculator/) — Size inverter kW, 2x surge, 51.2V/HV LiFePO4 bank, PV kWp, and 20GP/40HQ loading.
- [7 High-Outage Regional Solar Inverter Compliance Solutions](https://invertercraft.com/solutions/) — South Africa, Nigeria, Pakistan, Middle East 50°C, North America, Europe, and Philippines.
- [5 OEM Brand Comparison & LiFePO4 BMS Compatibility Matrix Pages](https://invertercraft.com/compare/) — Deye, Growatt, Voltronic Axpert, Victron TCO, and RJ45 CAN/RS485 BMS pinouts.
- [20GP/40HQ Container Loading & UN38.3 DG Class 9 Battery Shipping Guide](https://invertercraft.com/guides/solar-inverter-lifepo4-container-loading-un383-shipping-guide/) — Pallet counts, gross weights, MSDS, and sea-freight dangerous-goods paperwork.
