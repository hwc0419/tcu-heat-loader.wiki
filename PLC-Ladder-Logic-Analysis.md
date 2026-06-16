# PLC Ladder Logic Analysis

> **⚠️ RETIRED PROGRAM — kept for historical reference only.**
> The 1325-step program analysed below cannot be recompiled or flashed back to hardware: FPWIN Pro 7 strips the compiler-reserved registers R104/R105/R106 (the HMI stage-select relays) on recompile, reducing it to 1294 steps, and the DT1658/DT1659 references at steps 202–212 cause a runtime error 40 (I/O verify / operation error) when the program is actually run. The program currently on the PLC is `simplified_st_v3.st`, which replaces the entire fixed three-stage scheme described here with continuous MEWTOCOL-driven K control — see [MEWTOCOL Debugging](MEWTOCOL‐Debugging) and [Stepped Heat Load Test](Stepped‐Heat‐Load‐Test).
>
> The analysis below remains accurate as a description of how the original jig's standalone three-stage logic worked, which is useful context if the GT02 HMI or the original soft-start ramp behaviour ever needs to be referenced.

**Hardware:** Panasonic FP0-C14CRS  
**Programme:** PLC logic.pro (FPWIN Pro 7, 1325 steps) — **retired, see banner above**
**Connection:** AFC8503 cable, COM6, 9600 baud, 8O1  
**Status:** COM1 runtime port is **Unused** — PLC operates standalone, no RPi communication needed

---

## I/O Map

### Digital Inputs

| Address | Signal name | Logic | Function |
|---------|-------------|-------|----------|
| X0 | HEATER_ENABLE_IN | Active HIGH | Must be HIGH for Y4/W5 to activate |
| X1 | RUN_GATE | Active HIGH | Alternative run/start input (GT02 or pushbutton) |
| X2 | HEATER_INHIBIT | Active HIGH | HIGH = disable W5 enable output |
| X4 | DIRECT_LATCH | Active HIGH | Direct contactor latch input |
| **X5** | **SAFETY_TRIP** | **Active HIGH** | **CRITICAL: de-energises contactor + W5 immediately** |
| X3D–X3F | ANALOGUE_SEL | Various | Analogue channel select — GT02 wiring |
| WX2 | POWER_SETPOINT_ANA | 0–4000 counts | GT02 AO or potentiometer — 0–10V setpoint input |

X5 is the most safety-critical input. When X5=HIGH it simultaneously blocks Y0 (contactor) and Y4 (W5 enable). Likely connected to E-stop or RCCB trip signal — **verify on jig terminal strip before CP5 sign-off**.

### Digital Outputs

| Address | Connected to | Function |
|---------|-------------|----------|
| Y0 | Schneider TeSys contactor coil | Main heater contactor — 24VDC coil |
| Y1 | TBC | Status lamp or aux relay — mirrors Y0 with 1-scan delay |
| Y2 | TBC | Active during soft-start ramp |
| Y4 | W5 E1/E2 | W5 run enable — gated by R301 AND X0 AND NOT X2 |
| WY4 | W5 M/+/− | Analogue power setpoint — 0–4000 = 0–5V = 0–100% W5 |

---

## Key Data Registers

| Register | Inferred name | Description |
|----------|---------------|-------------|
| DT3 | ANALOGUE_INPUT_A | Primary analogue input — WX2 + DT1657 offset |
| DT9 | SETPOINT_REFERENCE | PID setpoint target |
| DT30–DT39 | PID_PARAMS[0..9] | F355 PID parameter block |
| DT70 | PWM_OUTPUT | PID output — written to WY4 when in range 1–3999 |
| DT300 | SYNC_CODE | Handshake — write 1234 to signal sync, clears after 100ms |
| DT1656 | HIGH_LIMIT_THRESHOLD | Upper trip threshold — DT4 > DT1656 sets R150 |
| DT1657 | ANALOGUE_OFFSET | Calibration offset added to WX2 raw count |
| DT1658 | LOW_LIMIT_THRESHOLD | Lower trip threshold — compiler reserves this address |
| DT1659 | HIGH_LIMIT_2 | Second upper threshold — compiler reserves this address |

**Note on DT1658/DT1659:** FPWIN Pro 7 compiler reserves these addresses on FP0-C14CRS, causing "Address is reserved for the compiler" errors in NW14 and NW59. **Correction from the original analysis:** this is not just a harmless tooling-only warning — it was later confirmed that referencing these registers at runtime (steps 202–212, the `ST_LT`/`OR_LT` comparisons against DT1658/DT1659) causes a genuine PLC error 40 (I/O verify / operation error) when the program runs. This, combined with the compiler also stripping the R104/R105/R106 stage-select relays on recompile (1325 steps → 1294 steps), means this program cannot be restored to working hardware as-is. See the retirement banner at the top of this page.

---

## Control Logic Flow

### Steps 0–56: Analogue Input Acquisition

Condition: X3F=LOW AND X3E=LOW.

Copies WX2 into DT3, adds DT1657 calibration offset. Nibble masking with WX3 depending on X3D state for second channel (DT5/DT6).

### Steps 57–95: Stage Selection and Contactor

HMI stage relays → WY4 preset:

| Relay | Stage | WY4 | W5 input | Approx watts |
|-------|-------|-----|----------|-------------|
| R104 | 500W | K500 | 1.25V | ~265W |
| R105 | 1000W | K1000 | 2.5V | ~616W |
| R106 | 2000W | K2000 | 5.0V | ~1400W |

Y0 (contactor) energised when any stage relay OR R300 (soft-start) is active AND X5=LOW.

### Steps 96–195: PID Control

F355 PID instruction runs every scan. Setpoint = DT9, PV = DT3. Output scaled to WY4. Y4 (W5 enable) driven by R301 AND X0 AND NOT X2.

### Steps 196–233: Fault Detection

| Relay | Condition | Meaning |
|-------|-----------|---------|
| R150 | DT4 > DT1656 | High-temp / over-range fault |
| R107 | DT3 outside DT1658–DT1659 window | Out-of-band alarm |
| R250/R200 | DT300 = 1234 | Sync handshake active |
| R165 | DT3 = DT9 | Setpoint reached |

### Steps 222–1324: Soft-Start Timer Chain

Triggered by R300. Sequence:

1. Wait 500ms (TMX 30, K50)
2. Write K875 to WY4 (~21.9% → ~440W)
3. Wait 51s (TMY 31, K510)
4. Ramp WY4 up: K875 → K876 → ... → K915 (200ms per step)
5. Ramp WY4 down: K915 → K914 → ... → K875 (200ms per step)
6. Hold K875 for 38s (T132, K380)
7. Write K0 → heater off

This triangular soft-start profile prevents thermal shock to the heating element.

---

## Open Items (as of original program — now retired, see banner above)

| Item | Priority | Status |
|------|----------|--------|
| X5 source | High | Not re-verified — this program is retired, recheck against `simplified_st_v3.st`'s I/O map if X5 is still in use |
| W5 ADJ trim pots | High | VR1/VR3 since recalibrated for full K0–4000 range under the new control scheme |
| Y1/Y2 function | Low | Not traced — likely unused in `simplified_st_v3.st` |
| Compiler errors NW14/NW59 | Resolved | Confirmed to be a genuine runtime fault (error 40), not harmless — see corrected note above. Avoided entirely in the replacement program by not referencing compiler-reserved registers. |
