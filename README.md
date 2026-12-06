# Wireless Communications Coursework Archive

<p align="center">
  <img src="assets/portfolio-motion.svg" alt="Wireless communications team reports on fading and link budgets" width="100%" />
</p>

Two team reports document the Wireless Communications course in class `22DTV_CLC1` at VNUHCM - University of Science. Both reports were submitted in December 2025.

## Reports

| Report | Scope | Pages |
|---|---|---:|
| [Wireless Communications assignment](BaiTap/BaiTapTTKD_Nhom1_22DTV_CLC1.pdf) | Worked problems in link budgets, equalization, OFDM, and MIMO. | 28 |
| [Wideband and narrowband fading project](DoAn/DoAnTTKD_Nhom1_22DTV_CLC1.pdf) | Flat and frequency-selective channel simulations with multipath and spectrum analysis. | 36 |

## Channel response figures

![MATLAB Channel Visualization plot of a single-tap impulse response and flat frequency response](assets/report/flat-fading-channel-response.png)

*Figure 3 from the project report, PDF page 14.* The single resolvable tap produces a frequency response with near-constant magnitude over the plotted band.

![MATLAB Channel Visualization plot of a multipath impulse response and frequency-selective response](assets/report/frequency-selective-channel-response.png)

*Figure 4 from the project report, PDF page 17.* The resolved multipath components produce frequency-dependent gain and deep nulls in the response.

## Review the results

1. Start with the channel assumptions in the project report.
2. Compare the impulse and frequency responses in Figures 3 and 4. Then review the transmitted and received spectra in Figures 5 and 7.
3. Trace the path-loss terms in the link-budget example before comparing received power across scenarios.
4. For executable MATLAB examples, open the [companion wireless laboratory](https://github.com/lhlizdabezt/ThucHanhTruyenThongKhongDay). This archive preserves the submitted reports. The original project scripts are separate.

## Downloads

The [latest release](https://github.com/lhlizdabezt/TruyenThongKhongDay/releases/latest) includes both reports and the extracted channel-response figures.

[Luong Hai Long](https://github.com/lhlizdabezt) · [LinkedIn](https://www.linkedin.com/in/lhlizdabezt)
