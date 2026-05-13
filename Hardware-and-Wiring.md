# Hardware and Wiring

## Jig Overview

The TCU++ heat load simulator is built around an existing in-house heat loader jig (SAP: 401087). The RPi 4 and associated hardware are added to the existing panel — no rewiring of the main power circuit.

```
Mains supply
    │
   RCCB (2P 40A 30mA) ← CP5 compliance
    │
   Schneider TeSys contactor ← controlled by FP0 Y0
    │
   HoTTemP W5SP4V030-24J SCR ← 0–5VDC setpoint from FP0 WY4
    │
   Reach Electrical 262627 heater (2kW)
    │
   Fluid circuit → TCU Circuit 2 heat load input
```

---

## Haake ASM TCU

| Parameter | Value |
|-----------|-------|
| RS232 connector | 25-pin Sub-D female |
| Baud rate | 2400 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Handshake | None |
| Cable | Straight-through DB9 F-F — NOT crossover |
| Adapter | FTDI DT5011 USB-RS232 |
| Linux port | `/dev/ttyUSB0` |
| Windows port | `COM5` (Toshiba Portege) |
| Normal BS status | `0x400400` — b2 bit 2 = main contactor ON |
| Setpoint range | 17.0–27.0°C (enforced in software) |

### RS232 Commands

| Command | Response | Description |
|---------|----------|-------------|
| `M<CR>` | `XX.XX C$` | Inlet temperature |
| `D<CR>` | `XX.X l/min$` | Flow rate — parsed as float |
| `SOLL<CR>` | `XX.XX C$` | Read current setpoint |
| `SOLL  XX.XX<CR>` | `$` | Set setpoint |
| `BS<CR>` | `XXXXXX$` | Status bytes (3 bytes hex) |
| `START<CR>` | `$` | Start temperature control |
| `STOP<CR>` | `$` | Stop temperature control |
| `ER<CR>` | `$` | Release alarm |
| `AFV<CR>` | stream | Fill and pretemperature control |
| `VT<CR>` | stream | Pretemperature control only |
| `CVE<CR>` | `$` | Close valve |
| `r YH<CR>` | `YH+XXX.XX$` | Heating correcting variable (%) |
| `r YK<CR>` | `YK+XXX.XX YY.YY$` | Cooling correcting variable (%) |

### BS Status Bytes

Normal healthy running state: `BS = 0x400400`

**Byte 1 (b1):**
| Bit | Meaning |
|-----|---------|
| 6 | Water level FULL exceeded (normal — always set) |
| 5 | Water level ASM not reached (alarm) |
| 4 | Water level MIN not reached (alarm) |
| 3 | Pump 2 operating temp exceeded (alarm) |
| 2 | Pump 1 operating temp exceeded (alarm) |
| 1 | Temperature exceeded 27°C (alarm) |
| 0 | Temperature below 17°C (alarm) |

**Byte 2 (b2):**
| Bit | Meaning |
|-----|---------|
| 7 | Unit auto shutdown |
| 6 | START/STOP commands blocked |
| 5 | Temperature out of 3–40°C range |
| 4 | Temperature sensor fault |
| 3 | Calibration fault |
| 2 | Main contactor activated (= 1 at START, 0 at STOP/ALARM) |
| 1 | Heating circuit fault |
| 0 | Operating pressure not reached |

**Byte 3 (b3):** hardware faults — see Haake manual page 33–34.

---

## PZEM-004T Energy Meter

| Parameter | Value |
|-----------|-------|
| Model | Peacefair PZEM-004T v3.0 |
| CT | 100A open split-core (clips around heater live wire) |
| Connection | RPi GPIO UART — no USB port used |
| Linux port | `/dev/ttyAMA0` |
| Windows port | `COM6` (USB-TTL adapter) |
| Protocol | Modbus RTU, 9600 baud, 8N1, slave `0xF8` |

### GPIO UART Wiring

| PZEM pin | RPi pin | GPIO |
|----------|---------|------|
| TX | Pin 10 | GPIO 15 (RX) |
| RX | Pin 8 | GPIO 14 (TX) |
| 5V | Pin 2 | 5V |
| GND | Pin 6 | GND |

### CT Installation

1. Open the split-core CT clamp
2. Clip around the heater **live wire only** — not neutral
3. Tap L/N voltage sense wires from W5 SCR output terminals
4. Connect voltage sense leads to PZEM V terminals

### Register Map (function code 0x04)

| Register | Parameter | Scale | Unit |
|----------|-----------|-------|------|
| 0x0000 | Voltage | ÷10 | V |
| 0x0001–0x0002 | Current (lo+hi uint32) | ÷1000 | A |
| 0x0003–0x0004 | Power (lo+hi uint32) | ÷10 | W |

All registers are integer-scaled — NOT IEEE 754 floats.

---

## HoTTemP W5 SCR Power Regulator

| Parameter | Value |
|-----------|-------|
| Model | W5SP4V030-24J |
| Control input | 0–5VDC (J suffix) |
| Rating | 30A, 200–480VAC, single-phase |
| Auxiliary power | 220VAC |
| Control mode | Phase angle |

### Analogue Scaling (FP0 WY4 → W5 Input)

| Stage | WY4 count | W5 input | Actual watts |
|-------|-----------|----------|-------------|
| 500W | K500 | 1.25V | ~265W |
| 1000W | K1000 | 2.5V | ~616W |
| 2000W | K2000 | 5.0V | ~1400W |

VR3 (Max) trim pot set to ~70% of rated capacity — thermal derating for enclosed panel installation per W5 installation guidelines. VR1 (BIAS) calibrated to allow all three stages to fire.

### W5 Terminal Connections

| Terminal | Connected to |
|----------|-------------|
| FS | Frequency sensing (mains zero-cross detection) |
| M | FP0 analogue output common (−) |
| + | FP0 WY4 analogue output signal |
| E2 | FP0 Y4 (run enable) |
| E1 | FP0 Y4 (run enable) |
| AC1/AC2 | 220VAC auxiliary power |

---

## PLC — Panasonic FP0-C14CRS

See [PLC Ladder Logic Analysis](wiki_plc_analysis.md) for full documentation.

Key I/O summary:

| Point | Function |
|-------|----------|
| Y0 | Contactor coil |
| Y4 | W5 run enable |
| WY4 | W5 analogue setpoint (0–4000 = 0–5V) |
| X5 | Safety trip — kills contactor + W5 immediately |
| COM1 | **Unused** at runtime — no serial communication |

Programming: FPWIN Pro 7, AFC8503 cable, COM6, 9600 baud, 8O1.

---

## RPi GPIO Summary

| Pin | GPIO | Function |
|-----|------|----------|
| 2 | 5V | PZEM-004T power |
| 6 | GND | PZEM-004T GND |
| 8 | GPIO14 TX | PZEM-004T RX |
| 10 | GPIO15 RX | PZEM-004T TX |
| USB | — | FTDI RS232 → TCU |

Future hardware (pending):
- GPIO8 (CE0): MAX31865 PT100 (water outlet temp)
- GPIO7 (CE1): MAX31855 thermocouple (element surface temp)
- GPIO4/5/6: MAX485 RS485 (heater Modbus)
