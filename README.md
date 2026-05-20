## Project 02 — ⚡ Dual DC Power Supply

[![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
[![Module](https://img.shields.io/badge/Module-Electronics%20%26%20Circuits-blue?style=flat-square)](https://img.shields.io/badge/Module-Electronics%20%26%20Circuits-blue?style=flat-square)
[![Simulation](https://img.shields.io/badge/Simulation-Multisim-orange?style=flat-square)](https://img.shields.io/badge/Simulation-Multisim-orange?style=flat-square)
[![Hardware](https://img.shields.io/badge/Hardware-Breadboard%20%2B%20PCB-grey?style=flat-square)](https://img.shields.io/badge/Hardware-Breadboard%20%2B%20PCB-grey?style=flat-square)

> A regulated dual-output DC power supply providing a fixed **5 V** rail (LM7805CT) and an adjustable **1.25 V – 12 V** rail (LM317T), converted from a 220 V AC mains supply. Designed in Multisim, built on a breadboard, and soldered onto a PCB.

---

### Overview

The circuit converts 220 V AC through five stages:

```
220V AC ──► Transformer ──► Bridge Rectifier ──► Smoothing Cap ──► LM317 / LM7805 ──► Load
```

| Stage | Component | Function |
|---|---|---|
| Step-down | 220:12 Transformer | Reduces 220 V AC to 12 V AC |
| Rectification | 4× 1N4007G | Full-wave bridge rectification |
| Smoothing | 1000 µF capacitor | Filters pulsating DC |
| Variable output | LM317T + 5 kΩ pot | Adjustable ~1.25 V – 12 V |
| Fixed output | LM7805CT | Stable 5 V |

---

### Key Specifications

```
Transformer:      220:12 V AC
Bridge diodes:    4× 1N4007G
Smoothing cap:    1000 µF  |  0.1 µF bypass
LM317 ref res:    240 Ω
Potentiometer:    5 kΩ
Output caps:      2× 4.7 µF
Load resistor:    1 kΩ
PCB size:         12 cm × 18 cm
```

---

### Results

**Simulation (Multisim):**

| Potentiometer | LM317 Output | LM7805 Output |
|---|---|---|
| 100 % | 12.05 V | 5.00 V |
| 50 % | 6.024 V | 5.00 V |

**Hardware measurements (breadboard):**

| Measurement Point | Value |
|---|---|
| After rectification | 11.14 V DC |
| Fixed output (LM7805) | 5.00 V DC |
| Variable output — high | 12.5 V DC |
| Variable output — mid | 8.59 V DC |
| Ripple (5 V rail) | No visible ripple ✅ |

---

### Reflection

> *"The 1000 µF smoothing capacitor was sufficient to eliminate visible ripple. In a future iteration, a larger capacitor bank or switched-mode design could reduce thermal dissipation across the linear regulators at higher load currents."*
