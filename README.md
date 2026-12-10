# QoS Analysis of UNSRI Library Wi-Fi (TIPHON Standard)

Measuring **throughput, delay, jitter, and packet loss** of the `@net-unsri-new` Wi-Fi network in the Universitas Sriwijaya (Indralaya) library during 4K YouTube streaming, and classifying the results with the **TIPHON** standard.

**Author:** [Your Name] | **Course:** Computer Networks (Jarkom) | **Program:** [Study Program]

## Overview

| Item | Detail |
|---|---|
| Location | Main reading area, UNSRI Library (same seat in all sessions) |
| Network | `@net-unsri-new` Wi-Fi |
| Traffic load | Continuous 4K YouTube streaming (same video, quality locked) |
| Sessions | Morning (10:07), Noon (14:31), Afternoon (15:57) |
| Capture tool | Wireshark (packet capture on one laptop) |
| Delay / jitter / loss | `ping 8.8.8.8` (100 packets per session; 139 in the morning session) |
| Analysis | Python (pandas, NumPy, Matplotlib) in Google Colab |
| Reference | Nisa et al., *Analisis QoS Menggunakan Standar Parameter TIPHON pada Jaringan Internet Berbasis Wi-Fi Kampus 1 Unjaya*, Teknomatika 17(1), 2024 |

## Formulas

- **Throughput (kbps)** = (total bytes × 8 / 1000) / capture duration (s)
- **Delay (ms)** = total RTT / number of replies (the reference journal divides by replies − 1; switch with `DELAY_JURNAL` in the notebook)
- **Jitter (ms)** = sum of |RTT(i+1) − RTT(i)| / (replies − 1)
- **Packet loss (%)** = (sent − received) / sent × 100
- **QoS score** = average of the four TIPHON indices

## Results

| Parameter | Morning (10:07) | Noon (14:31) | Afternoon (15:57) |
|---|---|---|---|
| Throughput (Mbps) | 24.33 | 16.21 | 22.20 |
| Delay (ms) | 29.15 | 33.81 | 23.77 |
| Jitter (ms) | 16.91 | 25.90 | 9.03 |
| Packet loss (%) | 0 | 2.00 | 0 |
| TIPHON index (throughput / delay / jitter / loss) | 4 / 4 / 3 / 4 | 4 / 4 / 3 / 4 | 4 / 4 / 3 / 4 |
| **QoS score** | **3.75** | **3.75** | **3.75** |
| **Category** | **Good** | **Good** | **Good** |

Score categories (TIPHON, per the reference journal): 3.8-4 Very Good | 3-3.79 Good | 2-2.99 Less Good | 1-1.99 Poor.

Key findings:
- Delay stayed far below the 150 ms limit in all sessions.
- Noon was the weakest session (highest jitter, the only packet loss at 2%).
- Afternoon was the most stable session (jitter 9.03 ms, no packet loss).

## Repository structure

```
.
├── README.md
├── .gitignore
├── notebooks/
│   └── QOS_Jarkom.ipynb        # analysis notebook (Google Colab)
├── data/
│   ├── qos_results.csv         # final QoS table
│   └── ping_rtt_*.csv          # per-session ping RTT (no other users' traffic)
├── figures/                    # bar chart, throughput-per-second chart, setup diagram
└── poster/                     # final poster
```

## Reproducing the analysis

The raw captures (`.pcapng` and full packet CSVs) are **not included**: they are large and contain traffic metadata of other users on the campus network. To rerun the notebook, export your own capture from Wireshark as CSV (columns: No., Time, Source, Destination, Protocol, Length, Info, Epoch Time, ICMP RTT, ICMP Seq, Src Port, Dst Port), place the files in `data/raw/` (ignored by git), and update `BASE` and `FILES` in the first notebook cell.

## Limitations

- One seat, one laptop, one day; results describe that setup, not the whole library network.
- Throughput reflects the demand of 4K streaming, not the maximum capacity of the Wi-Fi.
- Packet loss comes from 100 ping packets (1 lost ping = 1%).
- The morning data was recovered from an exported CSV because the original capture file was not saved.
- TIPHON gives jitter index 4 only for exactly 0 ms, so jitter is index 3 in all sessions.
