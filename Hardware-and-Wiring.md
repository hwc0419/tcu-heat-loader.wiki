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

**Currently non-functional** — the CT resistor overheated during a previous installation, and the unit needs replacement. See [Home](Home) for project status. The wiring/protocol details below describe the intended setup.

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

### Analogue Control (FP0-A21 → W5 Input)

The original fixed three-stage scheme (500W/1000W/2000W via WY4 0–5V) has been replaced by continuous K-based control: the RPi writes any K value 0–4000 to PLC DT100 over MEWTOCOL, which the PLC program passes through to the FP0-A21 analogue output module as 0–20mA, driving the W5's 4–20mA control input.

K↔watts is not linear — see [K↔Watts Conversion](K‐Watts‐Conversion) for the 71-point empirical sweep table and why piecewise-linear interpolation is used instead of a closed-form model. Roughly, K500 ≈ 58W (W5 minimum firing threshold) up to K3700+ ≈ 1959W (saturation, the W5/heater combination's practical maximum regardless of further K increase).

VR3 (Max) trim pot set to ~70% of rated capacity — thermal derating for enclosed panel installation per W5 installation guidelines. VR1 (BIAS) calibrated to allow the full K500–4000 range to fire correctly.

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

See [PLC Ladder Logic Analysis](PLC-Ladder-Logic-Analysis) for the original 1325-step program's analysis (now retired) and [MEWTOCOL Debugging](MEWTOCOL‐Debugging) for the current RPi↔PLC communication link and the signal integrity issue that was found and fixed there.

Key I/O summary:

| Point | Function |
|-------|----------|
| Y0 | Contactor coil |
| Y4 | W5 run enable |
| WY4 / FP0-A21 | W5 analogue setpoint, 0–20mA, driven by DT100 (K 0–4000) over MEWTOCOL |
| X5 | Safety trip — kills contactor + W5 immediately |
| COM (S/R/G terminals) | **MEWTOCOL-COM, 9600 baud, ODD parity** — RPi writes K to DT100 every step change, reads back for diagnostics |
| TOOL port | GT02 HMI panel + AFC8503 programming cable (mutually exclusive — only one device at a time) |

The original GT02 HMI button scheme (fixed 500W/1000W/2000W stages via R104/R105/R106) has been superseded by direct MEWTOCOL control from the RPi, which gives continuous 0–4000K control instead of three fixed buttons. The HMI panel itself is still physically present but its old ladder logic relays are no longer used.

**RS232 level shifting:** PLC COM port (RS232 levels) → MAX3232 (RS232↔TTL) → RPi UART (`/dev/ttyAMA0`, 3.3V TTL). The MAX3232's RS232 receiver loads the PLC's transmitter down from a healthy −10.24V to −8V when powered from the RPi's 3.3V rail — see [MEWTOCOL Debugging](MEWTOCOL‐Debugging) for the full diagnosis and the planned fix (USB-RS232 adapter, which has its own onboard power and won't load the line).

Programming: FPWIN Pro 7, AFC8503 cable, COM6, 9600 baud, 8O1.

---

## RPi GPIO Summary

| Pin | GPIO | Function |
|-----|------|----------|
| 1 | 3.3V | RTC power |
| 2 | 5V | PZEM-004T power |
| 3 | GPIO2 (I2C SDA) | RTC data |
| 5 | GPIO3 (I2C SCL) | RTC clock |
| 6 | GND | PZEM-004T GND |
| 8 | GPIO14 TX | PZEM-004T RX |
| 9 | GND | RTC GND |
| 10 | GPIO15 RX | PZEM-004T TX |
| USB | — | FTDI DT5011 RS232 → TCU Controller |
| USB | — | Touchscreen touch input |

RTC is a standard I2C module, keeping correct time across power cycles on a headless RPi with no internet/NTP access. **Not currently read by the app** — `daq_thread.py`'s `Sample.timestamp` comes from the RPi's own system clock (`time.time()`), not this module. Wired and available for future use.

**cp2102 (RS485-to-USB):** present on the board, but currently **disconnected**. It was wired to the Power Meter for an RS485 link that's no longer in use — the PZEM's CT resistor overheated during a previous installation attempt, and that link was never reconnected afterward. The PZEM connects via direct GPIO UART instead (see above), which is unrelated to and unaffected by the cp2102's status.

Future hardware (pending):
- GPIO8 (CE0): MAX31865 PT100 (water outlet temp)
- GPIO7 (CE1): MAX31855 thermocouple (element surface temp)
- GPIO4/5/6: MAX485 RS485 (heater Modbus)

