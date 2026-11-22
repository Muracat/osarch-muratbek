# Builds - four workstations for the second office

All prices: shop.kz (delivers across Kazakhstan), taken **2026-11-22**, see `budget.csv` and `evidence/vendor-quotes/`.

## The shared platform (and why the four machines are still different)

All four machines use the **same platform**: AMD socket **AM5**, **Gigabyte B650M D3HP** board, **DDR5**, the same case, power supply, cooler and SSD. That gives the director part of what he wanted ("buy the same machines"): one set of spare parts, one BIOS to update, one way to build and repair. AM5 is the socket AMD still sells new CPUs for (Ryzen 7000, 8000 and 9000 all fit it), so in 3–4 years a CPU can be swapped without changing the board.

What is **different** is where the money goes: CPU, memory and monitor are chosen per role, from the load.

Compatibility (checked as in Lab 3):

| Check | Result |
|---|---|
| CPU socket ↔ board socket | all three CPUs are AM5 ↔ B650M D3HP is AM5 |
| Board memory type ↔ memory | board: 4 × DDR5 slots ↔ DDR5-5200 / DDR5-5600 modules. The 8000G CPUs officially run DDR5-5200, so the 5600 kit simply runs at 5200 |
| M.2 slot ↔ SSD | board: 2 × M.2 PCIe 4.0 x4 ↔ Kingston NV3, M.2 2280, PCIe 4.0 |
| Video output | the board's 2 × DisplayPort + HDMI only work with a CPU that has graphics. **Every CPU chosen has integrated graphics** (740M, Radeon 2-CU, 780M) - no machine needs a graphics card to show a picture |
| Cooler ↔ case | AG400 is 150 mm tall ↔ case takes up to 160 mm |
| Power | worst case ≈ 65 W TDP CPU (≈ 90 W package power) + board, SSD, fans ≈ 140 W. A 650 W 80 PLUS Bronze unit is oversized on purpose: one PSU model for all four, and it already covers a future RTX 5060-class card (its product page asks for ≥ 550 W) |
| Monitor ↔ outputs | all three monitor models have DisplayPort/HDMI; the board has both |
| BIOS | PCPartPicker warns: the B650M D3HP supports the Ryzen 5 8500G from **BIOS F20**; an older BIOS must be updated first. The REV1.3 board is a recent revision and should ship with a new enough BIOS, but the version is checked before the first boot. If it is older, the shop updates it when assembling, or it is flashed from a USB stick (Gigabyte Q-Flash) |
| RAM ↔ cooler clearance | not checked by PCPartPicker. The AG400 is a single 120 mm tower and the AMD Radeon R5 modules have low heatsinks, so the first memory slot is not covered |

The CPUs are OEM (no cooler in the box) - that is why every build has a DeepCool AG400.

---

### Build 1 - accountant

**Load:** 1C:Accounting, Excel, a browser with the bank client and tax portal, NCALayer for the digital signature (ЭЦП). Eight hours a day, three or four programs at once. Peaks: month-end and quarterly tax reports, not CPU-heavy.
**Bottleneck:** none of the hardware - this load fits in ~6–8 GB of RAM and a 6-core CPU idles. What actually limits the accountant is **reliability and data safety** (a lost 1C database is a real business problem) and the **screen** they read numbers on all day. 1C and NCALayer require **Windows**.
**Trade-off:** the cheapest machine: Ryzen 5 8500G instead of a Ryzen 7 (saves ~37,000 KZT vs the 7700), **one 16 GB module** instead of 2 × 8 GB - single-channel memory is a bit slower for the integrated graphics, but it leaves **three free slots** for later. **Windows 11 Home, not Pro:** I first planned Pro for BitLocker disk encryption, but on the day I took the screenshots four prices had gone up (SSD, memory kit, PSU, Windows Home) and the total went 8,030 KZT over budget. Pro costs 23,000 KZT more than Home; a desktop that stays in a locked office is a smaller BitLocker risk than a laptop, and a nightly backup of the 1C database protects the data better than encryption does (recommended in README, section 2). Pro is the first thing to add if money is found. Alternative not taken: an AM4 / DDR4 office box (DDR4 16 GB ≈ half the DDR5 price), rejected because it splits the office into two platforms and AM4 gets no new CPUs.
**Total:** 544,310 KZT (`budget.csv`, rows 2–12)

### Build 2 - sales manager

**Load:** CRM in a browser, 30–40 tabs, Excel, about four hours of video calls a day, often all at once.
**Bottleneck:** **memory**, not CPU. Chrome with forty tabs plus a video call is around 11–12 GB, plus ~4 GB for Windows itself. On 16 GB the machine would start swapping (Lab 6) in the middle of a call with a customer.
**Trade-off:** the same cheap Ryzen 5 8500G as the accountant - a browser and a call do not need eight cores - and the money goes into **32 GB (2 × 16 GB, dual channel)** instead of 16 GB (+160,000 KZT). Windows 11 **Home**, not Pro: a four-person office has no domain or group policy, and Home runs the CRM and the browser just as well (saves 23,000 KZT). Alternative not taken: a Ryzen 7 with 16 GB - faster on paper, but it would swap during calls.
**Total:** 704,310 KZT (`budget.csv`, rows 13–23)

### Build 3 - web developer

**Load:** VS Code, 3–6 Docker containers (app, PostgreSQL, Redis, a reverse proxy), Node/npm builds, two or three browsers for testing, all day. Builds and `docker compose up` are CPU bursts that use all cores.
**Bottleneck:** **memory first, then CPU cores.** Each container takes its own slice of RAM, exactly like the guests in Lab 2: editor ~2 GB + browsers ~4 GB + database ~2 GB + 3–4 app containers ~4–6 GB + OS ~2 GB ≈ 14–16 GB, and a production-like build pushes past 20 GB. Builds scale with cores.
**Trade-off:** the OS is **Ubuntu LTS** - free and properly licensed (GPL / Canonical), and Docker runs natively on Linux, without the extra VM that Docker Desktop needs on Windows. The ~80,000–103,000 KZT a Windows licence would cost went into an **8-core Ryzen 7 7700** and a **27" 2560×1440** screen (more code on screen). Gave up: **64 GB** (another ~283,000 KZT) and a second monitor - 32 GB in 2 of 4 slots means 64 GB later is just adding the same kit. Alternative not taken: Ryzen 7 8700G (stronger graphics), not needed for code and 64,000 KZT more.
**Total:** 696,210 KZT (`budget.csv`, rows 24–34)

### Build 4 - designer

**Load:** Photoshop / Illustrator / Figma, large layered images (print and web), several documents open, colour-critical work all day. Assumed: graphics and photo, **not video or 3D** (see README, section 2).
**Bottleneck:** **the monitor** (if the colours on screen are wrong, everything printed is wrong) and **memory** (large PSD files; the integrated GPU also takes 2–4 GB of system RAM for itself). The GPU matters, but for 2D work less than these two.
**Trade-off:** **no separate graphics card.** An RTX 5060 costs ~330,000 KZT here today; instead the designer gets a **Ryzen 7 8700G**, whose Radeon 780M is the strongest integrated graphics among AM5 desktop CPUs of this generation and is used by Photoshop for GPU acceleration, and the money goes to a **factory-calibrated ASUS ProArt PA278CGV** (100% sRGB, 95% DCI-P3, ΔE < 2, 286,990 KZT) and **32 GB**. The board's x16 slot, the case (GPU up to 340 mm) and the 650 W PSU are ready for a card later. Windows 11 Home (Adobe runs on it). Alternative not taken: a cheap office monitor + RTX 5060 - faster filters, wrong colours.
**Total:** 1,040,200 KZT (`budget.csv`, rows 35–45)

---

## Budget summary

| Role | Total, KZT |
|---|---:|
| Accountant | 544,310 |
| Sales manager | 704,310 |
| Web developer | 696,210 |
| Designer | 1,040,200 |
| **Grand total** | **2,985,030** |
| Budget | 3,000,000 |
| **Reserve** | **14,970 (0.5%)** |

Memory is the largest single cost in three of the four machines: DDR5 prices in Kazakhstan are very high in November 2026 (a 2 × 16 GB kit costs more than the CPU). That is why every memory decision above is argued separately.
