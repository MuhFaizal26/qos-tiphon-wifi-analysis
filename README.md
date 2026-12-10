# QoS Analysis of UNSRI Library Wi-Fi (`@net-unsri-new`)

Measuring **Throughput**, **Delay**, **Jitter**, and **Packet Loss** on the Sriwijaya University Library Wi-Fi network using the **ETSI TIPHON** standard.

## Authors
| Name | NIM |
| :--- | :--- |
| **Ahmad Firasy Rahman** | `09011382429140` |
| **Muhammad Faizal Mirzah** | `09011382429122` |

*Department of Computer Systems, Faculty of Computer Science — Universitas Sriwijaya*

---

## Research Overview
Wi-Fi is the primary internet access for students at the Sriwijaya University Library, where video streaming and online learning require stable network performance. This study evaluates the Quality of Service (QoS) of the `@net-unsri-new` Wi-Fi network under continuous 4K YouTube streaming across three time sessions (**Morning**, **Noon**, and **Afternoon**) based on ETSI TIPHON indices.

## Methodology
* **Location:** Main Reading Area, Sriwijaya University Library
* **SSID:** `@net-unsri-new`
* **Test Setup:** One laptop positioned at a fixed seat across all sessions
* **Traffic Load:** Continuous 4K YouTube streaming + ICMP `ping 8.8.8.8`
* **Measurement Sessions:**
  * **Morning:** `10:07 WIB`
  * **Noon:** `14:31 WIB`
  * **Afternoon:** `15:57 WIB`

## Tools Used
* **Wireshark** — Real-time packet sniffing and traffic capture
* **Google Colab & Python** — CSV data extraction, QoS metric calculation, and chart visualization
* **Cisco Packet Tracer** — Network topology design, simulation, and ICMP connectivity testing

---

## Results Summary (ETSI TIPHON)

| Session | Throughput (Mbps) | Delay (ms) | Jitter (ms) | Packet Loss (%) | TIPHON Index | Percentage | Category |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Morning (10:07)** | 24.33 | 29.15 | 16.91 | 0.00% | 3.75 / 4 | 93.75% | Good |
| **Noon (14:31)** | 16.21 | 33.81 | 25.90 | 2.00% | 3.75 / 4 | 93.75% | Good |
| **Afternoon (15:57)** | 22.20 | 23.77 | 9.03 | 0.00% | 3.75 / 4 | 93.75% | Good |

### TIPHON Standard Reference
| Index Value | Percentage | Category |
| :---: | :---: | :---: |
| `3.80 – 4.00` | 95 – 100% | Very Good |
| `3.00 – 3.79` | 75 – 95% | Good |
| `2.00 – 2.99` | 50 – 75% | Fair |
| `1.00 – 1.99` | 25 – 50% | Poor |

---

## Key Findings & Recommendations
* **Overall Quality:** Library Wi-Fi achieved a **Good** rating (**3.75/4**, **93.75%**) for 4K streaming across all three sessions—just below the `3.80` threshold for *Very Good*.
* **Parameter Breakdown:** Throughput (`16.21–24.33 Mbps`), Delay (`23.77–33.81 ms`, well below the 150 ms limit), and Packet Loss (`0–2%`) all reached the *Very Good* range, while Jitter (`9.03–25.90 ms`) stayed in the *Good* range (`0–75 ms`).
* **Peak vs. Stable Session:** The **Noon** session (`14:31`) experienced the highest variation (`25.90 ms` jitter and `2%` packet loss), whereas the **Afternoon** session (`15:57`) was the most stable.
* **Recommendation:** Continuous monitoring during peak hours is recommended, and expanding future tests across more seats, devices, and days would strengthen the analysis.

---

## Repository Structure
```text
qos-tiphon-wifi-analysis/
├── data/
│   ├── perpus_pagi_1_laptop_bersih.csv   # Morning session Wireshark capture (10:07)
│   ├── perpus_siang_2.csv                # Noon session Wireshark capture (14:31)
│   └── perpus_sore_3.csv                 # Afternoon session Wireshark capture (15:57)
├── notebooks/
│   └── QOS_Jarkom.ipynb                  # Google Colab notebook for TIPHON calculation & charts
├── topology/                             # Cisco Packet Tracer (.pkt) network topology
├── poster/                               # Final research poster
└── README.md
