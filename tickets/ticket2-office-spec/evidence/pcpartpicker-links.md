# PCPartPicker lists

PCPartPicker does not price in tenge and does not list Kazakh shops, so it is used **only to check compatibility and estimated wattage**. All prices come from shop.kz (`../budget.csv`). Lists made on 2026-11-22.

| Build | PCPartPicker list | Compatibility | Estimated wattage |
|---|---|---|---|
| Accountant | https://pcpartpicker.com/list/bJjhYX | Warning: B650M D3HP needs **BIOS F20** for the Ryzen 5 8500G | 147 W |
| Sales manager | https://pcpartpicker.com/list/gsy9R4 | Warning: BIOS F20 for the Ryzen 5 8500G (same as above) | 160 W |
| Web developer | https://pcpartpicker.com/list/FXghYX | Ryzen 7 7700 is supported by the board's original BIOS | 160 W |
| Designer | https://pcpartpicker.com/list/wD6Lbp | Warning: BIOS update for the Ryzen 7 8700G (8000-series, like the 8500G) | 160 W |

All four lists also show PCPartPicker's standard disclaimer: *"Some physical constraints are not checked, such as RAM clearance with CPU Coolers."*

**What the warnings mean and why they are not a problem:**
- **BIOS F20.** The B650M D3HP came out before the Ryzen 8000G CPUs; the board recognises them from BIOS F20. This is a check before assembly, not an incompatibility: the REV1.3 board should ship with a new enough BIOS. If it does not, the shop updates it when assembling, or it is flashed from a USB stick with Gigabyte Q-Flash (see the compatibility table in `../builds.md`).
- **RAM clearance.** Not checked by the site. Checked by hand: the DeepCool AG400 is a single 120 mm tower and the AMD Radeon R5 modules have low heatsinks, so the first memory slot is not covered.

**What the wattage means for the power supply:** the highest estimate is 160 W. The 650 W MSI MAG A650BN is loaded to about 25%, which is the quiet, efficient part of its range. The headroom is deliberate: it covers the graphics card planned for the designer (README, question 1), which asks for a ≥ 550 W supply.

Parts in each list:

| Part | Accountant | Sales | Web developer | Designer |
|---|---|---|---|---|
| CPU | AMD Ryzen 5 8500G | AMD Ryzen 5 8500G | AMD Ryzen 7 7700 | AMD Ryzen 7 8700G |
| CPU cooler | Deepcool AG400 | same | same | same |
| Motherboard | Gigabyte B650M D3HP | same | same | same |
| Memory | 1 × 16 GB DDR5-5200 | 2 × 16 GB DDR5-5600 | 2 × 16 GB DDR5-5600 | 2 × 16 GB DDR5-5600 |
| Storage | Kingston NV3 1 TB | same | same | same |
| Case | Ocypus Gamma C50 | same | same | same |
| Power supply | MSI MAG A650BN | same | same | same |

If PCPartPicker did not have the exact AMD Radeon R5 modules, a DDR5 module of the same size and speed was used; the compatibility result is the same.
