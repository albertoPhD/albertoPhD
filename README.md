# Alberto López-García

**Telecommunications engineer · PhD researcher at UPCT · Fulbright visiting researcher at MIT**

I design control pulses for quantum sensors in diamond. At MIT, I study how to drive fast operations in superconducting circuits while limiting unwanted transitions. I use signal processing, numerical simulation and optimization to study how measurement and control errors affect performance.

I’m interested in industrial R&D and applications engineering roles that combine physical modeling with data analysis.

[Portfolio](https://albertophd.github.io/) · [Publications](https://scholar.google.com/citations?user=tftq8dUAAAAJ) · [LinkedIn](https://es.linkedin.com/in/alberto-l%C3%B3pez-garc%C3%ADa-4a0aa8205)

## Quantum error correction and control

| Project | What I tested and learned |
| --- | --- |
| [Real-time QEC feedback](https://github.com/albertoPhD/qec-realtime-feedback) | In a simulated eight-round repetition memory, feedback cut logical error from **3.25% to 1.48%**. Offline decoding reached **1.19%**. I also loaded five Q1ASM sequences into a Qblox dummy Cluster and decoded surface codes with Stim and PyMatching. |
| [Robust quantum control](https://github.com/albertoPhD/robust-quantum-control) | I compared five simulated control pulses across 400 calibration settings. Robust GRAPE reduced the worst gate error from **7.94% to 0.00371%** versus nominal GRAPE, at 2.70× the integrated squared drive. |

## Research papers and code

| Publication | Journal | Materials |
| --- | --- | --- |
| [Fast arbitrary qutrit gates for NV centers in the low-field regime](https://doi.org/10.1140/epjqt/s40507-026-00554-3) | EPJ Quantum Technology · 2026 | [Final PDF](https://github.com/albertoPhD/paper-2026-nv-qutrit-gates/blob/main/article.pdf) · [Notebooks and figure data](https://github.com/albertoPhD/paper-2026-nv-qutrit-gates) |
| [Full qubit control of the double quantum transition in NV centers for low-field or high-frequency sensing](https://doi.org/10.1140/epjqt/s40507-025-00358-x) | EPJ Quantum Technology · 2025 | [Final PDF](https://github.com/albertoPhD/paper-2025-nv-qubit-control/blob/main/article.pdf) · [Notebooks and data](https://github.com/albertoPhD/paper-2025-nv-qubit-control#figure-guide) |
| [The transfer tensor method: An analytical study case](https://doi.org/10.1063/5.0340784) | The Journal of Chemical Physics · 2026 | [Preprint](https://arxiv.org/pdf/2603.08458) · [Plotting notebook](https://github.com/albertoPhD/paper-2026-transfer-tensor-method/blob/main/TTM_Plots.ipynb) |

## Measurement and industrial applications

| Project | What I tested and learned |
| --- | --- |
| [Qutrit tomography](https://github.com/albertoPhD/qutrit-tomography) | At 5,000 shots per basis, correcting simulated detector errors reduced mean trace distance from **0.0789 to 0.0166** across 200 paired trials. |
| [Motor bearing diagnostics](https://github.com/albertoPhD/motor-bearing-monitor) | Vibration spectra identified the defect location in **20 of 24 recordings**. In a separate degradation dataset, a sustained alarm preceded the last recording in 9 of 11 test runs. |
| [CNC production scheduling](https://github.com/albertoPhD/cnc-recovery-planner) | After a simulated two-hour outage, optimized scheduling cut weighted tardiness by **59.4%** compared with earliest-due-date dispatch. Six orders were still late. |
| [Industrial procurement risk](https://github.com/albertoPhD/monte-carlo-risk) | I simulated **200,000 price shocks per scenario**. With strong correlation and heavy tails, partially fixing prices reduced the mean overrun in the worst 1% of months from €341k to €210k. |
| [Falcon 9 landing prediction](https://github.com/albertoPhD/falcon-9-landing-analysis) | I revisited my IBM capstone to correct data leakage. The selected classifier got **14 of 18 launches** right but missed four of the six negative cases. |
