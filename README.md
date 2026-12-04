# YDZ-InSitu-Optical-Compression-Benchmark
Empirical blind-test benchmark (seed=20261204, N=30) &amp; whitepapers for In-Situ Dimensionless Feature Compression (.ydz): up to 204.8x compression (99.51% BW saved), +20.55 dB OSNR gain, 0.9952 phase stability down to 0.1 nm, and zero-privacy optical handshake.

# In-Situ Dimensionless Feature Compression (`.ydz`) & Privacy-Preserving Optical Handshake

[![Zenodo DOI](https://shields.io)](https://doi.org)
[![Prior Work DOI](https://shields.io)](https://doi.org)
[![Patent Pending](https://shields.io)]()

> **Official Empirical Blind-Test Benchmark Suite (`seed=20261204`, $N=30$)**  
> **Core Inventor:** JUN-SHENG YU | **Commercialization:** Prismatic and Intelligent Diffusion Tech CO., LTD.

---

## 🔗 Architectural Continuity: From Channel Reach to In-Situ Physical Compute

This repository continues our prior 320 km SMF-28 optical communication benchmark ([DOI: 10.5281/zenodo.24770806](https://doi.org)) by addressing the upstream physical layer at the sensing origin:

1. **Overcoming the Von Neumann Bottleneck:** Shifts heavy backend CPU/GPU compute upstream into the optical physical layer under zero-bias (`0V`) and clockless (`0-CLK`) conditions.
2. **In-Situ Zero-Privacy ("Fingerprint Only, No Appearance"):** Strips raw pixels and absolute albedo at the sensor, transmitting solely scale-invariant dimensionless topological seeds (`.ydz`). Unauthorized continuous-pitch probing automatically collapses into a high-entropy diffraction fogging shield.
3. **Three-Stage System Evolution:** Moves seamlessly from frontend optical compute offloading (`DMPRP` / `DDMPRP`) $\rightarrow$ parallel complementarity with existing client-server backends $\rightarrow$ masterless peer-to-peer parallel handshake across heterogeneous AI and silicon photonics systems ($\Phi \in [0, 1]$).

---

## 📊 Random-Seed Blind Benchmark Results (`seed=20261204`, $N=30$)

Evaluated across international biomedical reference datasets (`BBBC001` human HT29 cells & `BBBC003` mouse embryo DIC microscopy):

| Blind Dataset | Samples | Raw Size | `.ydz` Packet | Compression | BW Saved | Raw OSNR | `.ydz` OSNR | OSNR Gain | Clockless Lock | 0.1 nm Stability |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`BBBC001_v1_images_dib`** | 6 | 768.0 KB | **5.89 KB** | **130.6×** | **99.23%** | 30.61 dB | **51.16 dB** | **+20.55 dB** | **100.0%** | **0.9952** |
| **`BBBC001_v1_images_tif`** | 12 | 768.0 KB | **5.50 KB** | **140.1×** | **99.28%** | 40.13 dB | **50.92 dB** | **+10.79 dB** | **100.0%** | **0.9952** |
| **`BBBC003_v1_images`** | 12 | 900.0 KB | **4.40 KB** | **204.8×** | **99.51%** | 44.67 dB | **55.75 dB** | **+11.08 dB** | **100.0%** | **0.9952** |

![Blind Test Dashboard Comparison](Blind_Test_Dashboard_Comparison.png)

---

## 📂 Repository Contents & Verification
* `In-Situ Dimensionless Feature Compression_ydz_and Privacy-Preserving Cross-System.pdf` — English Technical Whitepaper
* `原位無因次特徵壓縮與跨系統去隱私平行光通訊交握_突破馮·諾伊曼算力瓶頸與橫跨 7 個數量級.pdf` — Traditional Chinese Technical Whitepaper
* `Blind_Test_Results_Summary.json` — Complete 30-sample random-seed quantitative metrics
* `Blind_Test_ydz.py` — Black-box evaluation framework *(Note: Core proprietary mathematical kernels are excluded to protect trade secrets)*

---

## 🛡️ Intellectual Property Notice
Protected by **Taiwan Invention Patent Application No. 115149745** (Core Inventor: **JUN-SHENG YU**, Filing Date: Nov 29, 2026), with U.S. and international patent filings underway. All core demodulation algorithms and mathematical kernels remain proprietary trade secrets.
