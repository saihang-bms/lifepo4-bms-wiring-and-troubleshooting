# SaiHang LiFePO4 BMS Wiring Index & Troubleshooting

Wiring diagram directory for **24 SaiHang BMS, hardware PCM, and LCD display models**, along with connection limits and common troubleshooting checks.

- **HD Wiring Diagram Library (SVG & PNG):** https://www.shpcm.com/resources/#wiring-library
- **Troubleshooting by Symptom:** https://www.shpcm.com/faq/#find-by-symptom
- **SHBMS App & BmsTool V1.0.18 Downloads:** https://www.shpcm.com/resources/#software
- **Technical Support & Drawing Review:** https://www.shpcm.com/contact/ | `eb1@shpcm.com`

---

## 1. Wiring Diagram Index (24 Models)

> Confirm the board code, series count, rated current, and harness against your order drawing before wiring. For **10S, 13S, and 16S** boards, check the **All cells** diagram to verify every balance tap before plugging in the sense harness.

### Smart Bluetooth, ESS & Traction BMS (8 Models)

| Model | Series / Scope | Diagrams on Product `#wiring` Page |
|---|---|---|
| **[0976](https://www.shpcm.com/ble-bms/0976-4s-8s-smart-bms.html#wiring)** | 4S–8S Bluetooth (50 A / 100 A) | `4S · 50 A` (5-pin BT0–BT4) & `8S · 100 A` (9-pin BT0–BT8) |
| **[0973](https://www.shpcm.com/ble-bms/0973-4s-8s-smart-bms.html#wiring)** | 4S–8S Bluetooth (100 A / 150 A) | `4S · 100 A / 150 A` & `8S · 100 A` |
| **[0974](https://www.shpcm.com/ble-bms/0974-4s-8s-200a-smart-bms.html#wiring)** | 4S–8S Slim Bluetooth (200 A) | `4S · 200 A` & `8S · 200 A` |
| **[0975](https://www.shpcm.com/ble-bms/0975-4s-8s-300a-smart-bms.html#wiring)** | 4S–8S High-Current (4S 300 A ref) | `4S · 300 A` & `Optional heater` |
| **[0978](https://www.shpcm.com/ble-bms/0978-12s-17s-smart-bms.html#wiring)** | 12S–17S 48V Traction Bluetooth | `16S Overview` & `16S All cells` (J1 / J4) |
| **[0958](https://www.shpcm.com/home-storage-bms/0958-8s-16s-100a-can-bms.html#wiring)** | 8S–16S 100 A Rack ESS (CAN/RS485) | `16S Overview`, `16S All cells` & `RJ45 Parallel link` |
| **[0977](https://www.shpcm.com/home-storage-bms/0977-8s-16s-200a-ess-bms.html#wiring)** | 8S–16S 200 A ESS (CAN/RS485/LCD) | `16S Overview`, `16S All cells` & `RJ45 Parallel link` |
| **[SH924](https://www.shpcm.com/ble-bms/421.html#wiring)** | 7S–16S Bluetooth | `System layout` only |

### Hardware Protection Boards / PCM (15 Models)

| Model | Reference Layout | Notes |
|---|---|---|
| **[0807](https://www.shpcm.com/hardware-solution/0807-4s-100a.html#wiring)** | 4S 100 A Common-Port | No comms/display; 1 external cell NTC + 1 onboard NTC |
| **[0801 (`SH04A0B0801`)](https://www.shpcm.com/hardware-solution/426.html#wiring)** | 4S | Full wiring reference |
| **[0809 (`SH04K0B0809`)](https://www.shpcm.com/hardware-solution/427.html#wiring)** | 4S | Full wiring reference |
| **[SH21F0B831](https://www.shpcm.com/hardware-solution/405.html#wiring)** | 8S | Full wiring reference |
| **[SH0420B868](https://www.shpcm.com/hardware-solution/406.html#wiring)** | 4S | Full wiring reference |
| **[SH1315B707](https://www.shpcm.com/hardware-solution/408.html#wiring)** | 10S Overview & All cells | Verify every tap on the All cells diagram |
| **[SH2140B773](https://www.shpcm.com/hardware-solution/409.html#wiring)** | 4S | Full wiring reference |
| **[SH2140B714](https://www.shpcm.com/hardware-solution/410.html#wiring)** | 4S | Full wiring reference |
| **[SH21C0B715](https://www.shpcm.com/hardware-solution/411.html#wiring)** | 4S | Full wiring reference |
| **[SH21F0B663](https://www.shpcm.com/hardware-solution/412.html#wiring)** | 4S | Full wiring reference |
| **[SH21A0B880](https://www.shpcm.com/hardware-solution/413.html#wiring)** | 4S | Full wiring reference |
| **[SH14F0B851](https://www.shpcm.com/hardware-solution/414.html#wiring)** | 4S | Full wiring reference |
| **[SH14A0B012](https://www.shpcm.com/hardware-solution/416.html#wiring)** | 4S | Full wiring reference |
| **[SH1425B718](https://www.shpcm.com/hardware-solution/407.html#wiring)** | 13S Overview & All cells | **Cell taps only** (does not specify power connections) |
| **[SH14A0B874](https://www.shpcm.com/hardware-solution/415.html#wiring)** | 4S | **Cell taps only** (does not specify power connections) |

### LCD Display Monitors (Two Different Wiring Methods)

| Model | Interface & Compatibility | Wiring Rules |
|---|---|---|
| **[SH926S (`3005010001`)](https://www.shpcm.com/option-board/sh926-bms-lcd-display.html#wiring)** | 4P 2.0 mm UART (`1 RX / 2 TX / 3 VCC / 4 GND`) for `0976 / 0973 / 0974 / 0975 / 0978` with display option | Standard orders without a display leave board Pin 3 as `NC`. **Connect only with power off.** |
| **[SH926H (`3005020001`)](https://www.shpcm.com/option-board/sh926-bms-lcd-display.html#wiring)** | Independent 4-wire shunt (10–60 V DC), compatible with hardware PCMs such as `0807` | **Required connection order:** `1 GND (B−)` → `4 SENSE−` → `3 SENSE+` → `2 VCC (B+)`. Do not reverse polarity; keep sense leads clear of high voltage. |

---

## 2. Common Troubleshooting Checks

Record logs, alarm codes, and the full board order code before changing hardware or parameters. Do not bypass protection cutoffs or rewire live packs.

| # | Symptom | First Checks to Record | Reference Guide |
|---|---|---|---|
| **1** | **Heater on, no charge in cold weather** | Record order code, heater option, NTC temperature, and whether cells are **cooling** or **warming** (on `0975`, ≤ 0°C is heat-only; charging resumes at 5°C while warming). Do not bypass cold-charge cutoff. | [Cold-Weather Heating Stages](https://www.shpcm.com/guides/cold-weather-lifepo4-bms-heating-control/) |
| **2** | **Trip at inverter or controller startup** | Save lowest pack voltage, startup waveform, peak duration, and trip time. Rated watts alone cannot predict capacitive inrush. Do not raise protection thresholds to cover undersizing. | [Inverter Surge Sizing](https://www.shpcm.com/guides/inverter-sizing-capacitive-load-lifepo4-bms/#inverter-2000w) · [48V Controller Guide](https://www.shpcm.com/guides/16s-48v-bms-forklift-tricycle-two-wheeler-guide/) |
| **3** | **No communication or startup after parking** | Record parking duration, lowest cell voltage, active alarms, and firmware version. Check sleep trigger conditions for the exact order code before attempting recovery. | [0978 Sleep & Traction Notes](https://www.shpcm.com/guides/16s-48v-bms-forklift-tricycle-two-wheeler-guide/) |
| **4** | **Missing parallel pack or charge limited near 5 A** | Verify master address `1` and followers `2–15`, RJ45 port, protocol ID, and firmware. Check charge current separately before limiting (`5 A` triggers > 100 A on `0958` or > 200 A on `0977`). | [Parallel ESS Requirements](https://www.shpcm.com/guides/parallel-ess-battery-pack-bms-requirements/) · [Protocol Matrix](https://www.shpcm.com/guides/inverter-can-rs485-protocol-compatibility-guide/#protocols) |
| **5** | **App, display, and PC readings differ** | Record full board code, `SHBMS` app / `BmsTool V1.0.18` version, cables, occupied ports, and time-matched readings. Exclude `0807` (no comms). Separate inverter settings from BMS readings. | [App, Display & PC Setup](https://www.shpcm.com/guides/shbms-bluetooth-app-uart-pc-setup/#software-screens) |
| **6** | **Battery pack has no output** | Save operating state, alarms, and fault history (or send a redacted label and order code if there is no comms). A one-time recovery does not confirm normal operation. Keep the pack closed and do not bypass protection. | [No-Output Checklist](https://www.shpcm.com/news/105.html) |

---

## 3. Series & Parallel Limits

- **4S–8S Bluetooth BMS (`0976`, `0973`, `0974`, `0975`):** Only approved order configurations support series pack connection, with total full-charge string voltage limited to **≤ 60 V** ([Series & Parallel Guide](https://www.shpcm.com/guides/series-parallel-lifepo4-bms-guide/)).
- **12S–17S Traction (`0978`) & 8S–16S ESS (`0958`, `0977`):** **Do not connect packs in series.** A 100 V MOSFET rating is a component limit, not approval for series pack wiring.
- **Lanmao Power / SHBMS App Note:** Earlier documentation referred to the *Lanmao Power* app. Current boards use the **SHBMS** app and **BmsTool V1.0.18**, available at https://www.shpcm.com/resources/#software. Confirm your board model and firmware version before pairing.

---

## Related Repositories

- [lifepo4-bms-reference](https://github.com/saihang-bms/lifepo4-bms-reference) — 4S–16S active LiFePO4 BMS selection tables, English PDF briefs & cold-weather heating logic
- [ess-inverter-can-rs485-protocols](https://github.com/saihang-bms/ess-inverter-can-rs485-protocols) — 21 CAN/RS485 inverter protocols across 16 brands for 0958/0977, 15-pack parallel & 5 A charge-limit rules
- [SaiHang BMS GitHub profile](https://github.com/saihang-bms)
