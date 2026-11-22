# Ticket 2 - Kitting out the new office

Name: Dinmukhamed Muratbek · Date: 2026-11-22 · Prices: shop.kz, 2026-11-22

## 1. What was asked

> **From:** Daniyar K. (Director)
> **Subject:** computers for the new office
>
> We are opening the second office and need four computers - accountant, sales, web developer, designer. Budget 3,000,000 tenge for everything. Everyone says we should just buy the same four machines, is that right? Make sure they last a few years. Monitors included.

## 2. What was actually needed

**Four identical machines is the wrong answer.** The four people put four different loads on a computer, so each machine runs out of a *different* resource first:

| Role | Load | What runs out first |
|---|---|---|
| Accountant | 1C, Excel, bank client, NCALayer | nothing in the hardware - reliability, data safety and the screen matter; 1C and the digital signature need **Windows** |
| Sales | CRM in 30–40 tabs + 4 h of video calls | **memory** |
| Web developer | editor, Docker containers, database, browsers | **memory**, then **CPU cores** |
| Designer | Photoshop/Illustrator/Figma, large files | **colour-accurate monitor** and **memory** |

Four identical "average" machines would overpay for the accountant and underpay for the developer and the designer; four identical strong machines do not fit the budget (see section 3, question 2: four comparable pre-built PCs cost 3,169,960 KZT *without* monitors). The director's instinct is not all wrong, though: identical parts are easier to repair. So I kept **one platform** (AM5, the same board, case, PSU, SSD, cooler) and made **CPU, memory and monitor** different per role.

**What the request left out:**
- the **operating system** - a licence per machine, and it costs 80,000–103,000 KZT each;
- **keyboards and mice** (I included a basic set);
- a **headset/webcam** for the sales manager's four hours of calls (not included - see assumptions);
- a **UPS** and a **nightly backup** for the accountant's 1C database (not included - see assumptions; this is my first recommendation after the computers themselves);
- an office suite (Microsoft 365 or similar), the network, and who assembles the machines.

**What I would ask Daniyar, and what I assumed instead:**

| Question I would ask | What I assumed |
|---|---|
| Is the 3,000,000 for hardware + monitors only, or also software, UPS, headsets? | Hardware, monitors, OS licences and keyboard/mouse are inside the budget. UPS, backup disk, headset and an office suite are a **separate, small purchase** that I list as a recommendation |
| How many years is "a few"? | **4–5 years** - a current socket (AM5) with an upgrade path, DDR5, free memory slots |
| Which accounting software? Is a digital signature needed? | **1C + NCALayer** - Windows is mandatory for the accountant |
| Does the designer do print, video or 3D? | **Photo and graphic design, print and web, no video/3D** - a calibrated monitor matters more than a graphics card |
| Does the developer's company standard require Windows? | **No** - Ubuntu LTS, Docker runs natively |
| Does the office have a domain / central management? | **No** (four people) - Windows 11 Home on the three Windows machines; Pro (BitLocker) for the accountant was cut when prices rose on the day - see `builds.md` |
| Will the office provide headsets, cables, network? | Yes, from the existing office stock |
| Can we buy OEM Windows licences together with the parts in one order? | **Yes** - OEM licences are sold "only together with a computer"; buying all the parts of the computer in the same order from the same shop counts. If the shop refuses, retail BOX licences cost +9,000 KZT in total and the budget still holds, with only 5,970 KZT left (see section 5) |

## 3. What I did

1. **From role to load.** For each person I wrote down what they run, for how long and how many things at once (`builds.md`).
2. **From load to bottleneck.** For each load I named the resource that runs out first and estimated it with numbers (memory in GB, as in Labs 2 and 6).
3. **From bottleneck to parts.** One shared AM5 platform; the money for each role goes to its bottleneck: memory for sales and the developer, a calibrated monitor for the designer, the cheapest possible machine for the accountant. Every CPU has integrated graphics, so **no machine needs a graphics card** - that alone saves ~330,000 KZT per machine compared with adding an RTX 5060.
4. **Compatibility** - socket, DDR5, M.2, cooler height, power - checked part by part (table in `builds.md`) and with PCPartPicker (`evidence/pcpartpicker-links.md`).
5. **Prices** - every part from **shop.kz**, which delivers across Kazakhstan, all taken on **2026-11-22**, each with a screenshot (`evidence/vendor-quotes/`).

**Result:** four builds, **2,985,030 KZT** in total, reserve **14,970 KZT** (`budget.csv`).

| Role | CPU | Memory | Monitor | OS | Total, KZT |
|---|---|---|---|---|---:|
| Accountant | Ryzen 5 8500G | 16 GB (1 × 16) | 23.8" IPS FHD | Windows 11 Home | 544,310 |
| Sales | Ryzen 5 8500G | 32 GB (2 × 16) | 23.8" IPS FHD | Windows 11 Home | 704,310 |
| Web developer | Ryzen 7 7700 | 32 GB (2 × 16) | 27" IPS 2560×1440 | Ubuntu LTS | 696,210 |
| Designer | Ryzen 7 8700G | 32 GB (2 × 16) | 27" ProArt, calibrated, 100% sRGB | Windows 11 Home | 1,040,200 |

Details: [`builds.md`](builds.md) · prices: [`budget.csv`](budget.csv) · pre-built comparison: [`prebuilt.csv`](prebuilt.csv)

### The director's three questions

**1. Which machine will you upgrade first, eighteen months from now, and why?**
The **designer's**: add a **graphics card** (RTX 5060-class) in the free PCIe x16 slot. I deliberately left it out to pay for the calibrated monitor, and the integrated Radeon 780M is the first thing large Photoshop documents will outgrow. Everything is prepared: the 650 W power supply covers the ≥ 550 W the card asks for, and the case takes cards up to 340 mm. Second in line: the **web developer's memory** from 32 to 64 GB - two of four slots are free, so it is one more identical 2 × 16 GB kit, nothing thrown away. In 18 months DDR5 prices should also be lower than today's.

**2. Pre-built machines vs building them - what do we gain and what do we lose?**
Comparable pre-built business PCs at the same shop on the same day (`prebuilt.csv`): Lenovo ThinkCentre Neo 50s Gen 6 (16 GB) **499,990 KZT** for the accountant and ThinkCentre M70t Gen 6 (32 GB) **889,990 KZT** for each of the other three - **3,169,960 KZT for the four system units alone**, before monitors and Windows, and every one of them has a **512 GB** SSD, half of the 1 TB requirement. My four system units (without monitors, OS and keyboards) cost **2,230,920 KZT**.
*We gain* with pre-built: one manufacturer warranty for the whole machine (one phone call instead of finding which part failed), on-site service options from Lenovo/HP, no assembly time, Windows pre-installed and activated, a tested and certified configuration.
*We lose:* **939,040 KZT** (≈ 31% of the budget), the choice of parts (no 1 TB SSD, no choice of 16 vs 32 GB per role, no calibrated monitor), and the upgrade path - business SFF/tower PCs often have proprietary power supplies and fewer slots. The shop's own assembly (WW-KZ, i5-14400, 16 GB, 512 GB, 374,490 KZT) is cheaper but has the same 512 GB problem.
For this office and this budget, building wins; for an office with no one to maintain the machines, pre-built would be the safer choice.

**3. Who will complain about performance within a month, and about what?**
The **designer** - about **Photoshop slowing down on large, many-layered files and GPU-heavy filters** (Liquify, blur gallery, smart-object previews). That is exactly my trade-off: no graphics card, and the integrated GPU borrows 2–4 GB of the 32 GB system memory. The colours on screen will be right; the speed on the heaviest files will be the weak spot. If the designer turns out to do video too, the GPU from question 1 moves from "in 18 months" to "now".

## 4. Evidence

| File | What it proves |
|---|---|
| [`budget.csv`](budget.csv) | every part with model, price in KZT, link to the shop.kz product page and the date; totals per role, grand total ≤ 3,000,000 |
| [`prebuilt.csv`](prebuilt.csv) | pre-built alternatives with prices and dates, for question 2 |
| [`builds.md`](builds.md) | load → bottleneck → trade-off for each build; the compatibility table |
| [`evidence/pcpartpicker-links.md`](evidence/pcpartpicker-links.md) | one PCPartPicker list per build - compatibility and estimated wattage (PCPartPicker does not price in tenge, so it is used only for that) |
| [`evidence/vendor-quotes/`](evidence/vendor-quotes/) | a screenshot of every price used, with the shop.kz address bar and the date visible |

## 5. What I would do differently

- **Compare memory prices at a second vendor.** Memory is 27–41% of the cost of three of the four builds (282,990 KZT per 32 GB kit), and I priced it at one shop. A 5–10% difference at DNS or Kaspi on four memory purchases would be 50,000–100,000 KZT - more than my whole reserve.
- **Leave a real reserve.** Between the first price check and the screenshots (the same afternoon) four prices went up by 44,760 KZT in total and my budget went 8,030 KZT over. I had to take the accountant from Windows Pro to Home to get back under. Next time I would plan to a 5% reserve (~150,000 KZT), because Kazakh memory and SSD prices move within hours, not months.
- **Ask about the OEM licence before building the budget around it.** If the shop insists on retail (BOX) Windows, the three licences cost +9,000 KZT and the reserve shrinks to 5,970 KZT.
- **Put the UPS and backup into the budget from the start.** I listed them as "a separate purchase"; for an accountant they are not optional.
